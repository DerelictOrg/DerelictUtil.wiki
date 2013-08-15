There are two modules of which users of any binding built on top of DerelictUtil should be aware. The first is <tt>derelict.util.exception</tt>. The second is <tt>derelict.util.loader</tt>. 

###Exceptions
Derelict's custom exceptions reside in the <tt>derelict.util.exception</tt> module. The root exception is <tt>DerelictException</tt>. When calling the <tt>load</tt> method of any loader derived from <tt>SharedLibLoader</tt>, this root exception can be caught to indicate that the library failed to load.

For more specific exception handling, there are two subclasses of <tt>DerelictException</tt>.

The first, <tt>SharedLibLoadException</tt> is thrown when a loader fails to load a shared library from the file system. This is usually due to one or two reasons. The most common reason is that the shared library is not on the system path. By default, the loaders search the default system path, which varies across operating systems. Loaders also allow users to specify an absolute path to a shared library. If this exception is thrown in this case, it means the library was not present at that path.

The second exception is <tt>SymbolLoadException</tt>. When this exception is thrown, it indicates that the shared library was successfully loaded into the application's address space, but an expected function symbol was not found in the library. This exception is commonly seen when attempting to load a shared library of a version that does not match that against which the binding was created. For example, a binding might be created for the library libFoo 1.2. Perhaps libFoo 1.1 is on the system, but that version of the library is missing or two functions that were added in 1.2. When the loader attempts to find one of those functions in the library, it discovers the function is missing and throws a <tt>SymbolLoadException</tt>. A similar case happens if a newer version of a library has been released that removes on or more functions.

Normally, it is not necessary to distinguish between <tt>SharedLibLoadExceptions</tt> and <tt>SymbolLoadExceptions</tt> in code. Often, it is enough to catch the generic <tt>Exception</tt>, but in cases where a distinction is necessary, then <tt>DerelictException</tt> should serve the purpose. The error messages contained in each type of exception provide enough detail to distinguish the difference. The two subclasses exist solely for those rate cases where it might be beneficial to catch them separately.

#### Selective Symbol Loading

DerelictUtil also provides a mechanism that I call <i>selective symbol loading</i>. This allows a user to prevent a <tt>SymbolLoadException</tt> from being thrown in specific cases. For instance, in the libFoo example above, where the binding was made for 1.2, but the user might have 1.1 installed, selective symbol loading can be used to ignore the new 1.2 functions that are missing from the 1.1 version.

The module <tt>derelict.util.exception</tt> declares two type aliases, <tt>MissingSymbolCallbackFunc</tt> and <tt>MissingSymbolCallbackDg</tt>, each that take a single  <tt>string</tt> parameter that is the name of a missing symbol. The former is a function pointer, the latter a delegate. A missing symbol callback of either type can be set on any instance of <tt>SharedLibLoader</tt> via its <tt>missingSymbolCallbck</tt> property, passing either a function pointer or a delegate as the sole parameter. When a missing symbol is encountered, the loader will call the callback if one has been set. If the callback returns <tt>ShouldThrow.No</tt>, the symbol will be ignored and no exception will be thrown. Conversely, returning <tt>ShouldThrow.Yes</tt> causes the exception to be thrown. An example follows.

```D
ShouldThrow missingSymFunc( string symName ) {
    // Assume getBar is a function added in libFoo 1.2. Our application does not
    // use getBar, so libFoo 1.1 is acceptable. So if we find that getBar is missing,
    // don't throw. This will allow version 1.1 to load.
    if( symName == "getBar") {
        return ShouldThrow.No;
    }

    // Any other missing symbol should throw.
    return ShouldThrow.Yes;
}

void loadLibFoo() {
    // First, set the missing symbol callback.
    DerelictFoo.missingSymbolCallback = &missingSymFunc;

    // Load libFoo
    DerelictFoo.load();
}
```
###Loading

Although it is possible to bind a shared library using Derelict's low-level shared library API, it is not useful to expose such a binding to end users. Instead, anyone using a binding built on DerelictUtil should always be interfacing with the loader API as defined in the module <tt>derelict.util.loader</tt>.

The module declares a single class, <tt>SharedLibLoader</tt>, which exposes a handful of methods to load and unload shared libraries. Bindings typically subclass this class to create a custom loader for a specific library. Users can then call public methods of the <tt>SharedLibLoader</tt> class on instances of the subclass. Bindings in DerelictOrg all follow the convention that loader instances are exposed globally, shared across threads, and are instantiated in static module constructors. So using a loader for a hypothetical libFoo might look like this.

```D
import derelict.foo.foo;

void loadFoo() {
    DerelictFoo.load();
}
```

<b>void load()</b> - this method is the version of load that is most commonly called. Each instance of <tt>SharedLibLoader</tt> should have one or more default, platform-specific shared library names that it searches for. For example, "libFoo.dll" on Windows and "libFoo.so, libFoo-1.2.so" on Linux. Calling the parameterless version of <tt>load</tt> will cause the loader to attempt to load the library using the default name(s). If the library fails to load, a <tt>DerelictException</tt>, either <tt>SharedLibLoadException</tt> or <tt>SymbolLoadException</tt>, will be thrown.

```D
try {
    DerelictFoo.load();
} catch( DerelictException de ) {
    Log.writefln( "Failed to load libFoo: %s", de.msg );
}
```

<b>void load( string names )</b> - this version of <tt>load</tt> takes a string containing one or more shared library names. If multiple names are passed, they should be separated by commas (spaces following the commas may be included for readability, but are not required). The loader will attempt to find each library name in the string, from left to right, until either one of them is opened successfully or all of them have failed to open. In the case of total failure, a <tt>DerelictException</tt> will be thrown. It will be the head of an exception chain containing one instance of <tt>SharedLibLoadException</tt> for each library that failed to load. The error message for each exception can be read by following the <tt>next</tt> field of each exception. Once one library is found and opened, loading may fail if an expected symbol is missing from the library. In this case, no attempt will be made to use any remaining library names in the <tt>names</tt> string. Instead, <tt>SymbolLoadException</tt> may be thrown. Note that the same exception behavior can apply to the parameterless version of <tt>load</tt> if a binding attempts to load multiple library names by default.

```D
try {
    // This attempts to load first from an app subdirectory, then from the global search path.
    DerelictFoo.load( "/sharedLibs/libFoo.dll, libFoo.dll" );
} catch( SymbolLoadException sle ) {
    Log.writefln( "libFoo is missing a symbol: %s", sle.msg );
} catch( SharedLibLoadException slle ) {
    Log.writeln( "Failed to load libFoo: " );
    Log.writeln( "\t%s", slle.msg );
    Log.writeln( "\t%s", slle.next.msg );  
}
```

<b>void load( string[] names )</b> - this version of <tt>load</tt> behaves the same as the one above, the only difference is that one or more library names are passed as an array rather than as a single, comma-separated string.

<b>void unload()</b> - a shared library can be unloaded at any time by calling this method. All bindings under the DerelictOrg umbrella do this automatically via module destructors when an app exits. Be aware that all function pointers that were assigned a value via a <tt>load</tt> method from the same object on which <tt>unload</tt> is called will no longer be valid. Attempting to call one of them will result in the application crashing, usually with an <tt>Access Error</tt>.

<b>bool isLoaded()</b> - returns <tt>true</tt> if a shared library is currently loaded, and <tt>false</tt> otherwise. This is very useful for cleaning up resources in a C library as an application is shutting down. 

```D
// If a library has some sort of cleanup or termination function, guarding it with a call
// to isLoaded will ensure that it isn't called if the library isn't loaded Doing so can cause
// an access violation, since function calls in a dynamic binding are made through function pointers.
if( DerelictFoo.isLoaded ) {
    fooShutdown();
}
```

<b>void missingSymbolCallback( MissingSymbolCallbackDg callback )</b> - sets the callback to be called in the case that a symbol is missing from a shared library. The single parameter is a delegate. See the section on [Selective Symbol Loading](https://github.com/DerelictOrg/util/wiki/DerelictUtil-for-Users#selective-symbol-loading) above for details.

<b>void missingSymbolCallback( MissingSymbolCallbackFunc callback )</b> - same as above, except that the parameter is a function pointer.