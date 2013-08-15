DerelictUtil is the foundation for all packages under the DerelictOrg umbrella. The heart of the library is its cross-platform shared library loading framework. Additionally, it provides some platform-specific modules that can be useful when binding to certain C libraries.

DerelictUtil is doesn't exists solely as a dependency for Derelict libraries. Any D programmer who wants to implement a D binding to a C shared library will find it useful. It provides two ways to do so. At the lowest level there is a shared library API that can be used directly or can serve as the foundation for higher-level loaders. The library also exposes a high-level loader API that can be extended to implement a loader for a given shared library.

The two pages below are divided based on the two different ways to use DerelictUtil. The first describes the API that is most beneficial to users of a Derelict binding. The second explains how to use DerelictUtil to create custom bindings. Anyone using Derelict to implement a binding should be familiar with both sections.

[DerelictUtil for Users](https://github.com/DerelictOrg/util/wiki/DerelictUtil-for-Users)

[DerelictUtil for Implementors](https://github.com/DerelictOrg/util/wiki/DerelictUtil-for-Implementors)