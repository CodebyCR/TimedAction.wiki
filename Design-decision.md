## 10. August 2023

- For reasons of stability and more result oriented perspective, will this framework use [gtest](https://google.github.io/googletest/) in near future.<br/>~This stands in contrast to the Target~  `Independent of third-party libraries`[^1] . Unfortunately C++ don't support nativ tests, because of this I see this step as a necessary evil to introduce [TDD](https://en.wikipedia.org/wiki/Test-driven_development). 
- Furthermore, in the near future [bazel](https://bazel.build/) will be supported by this library, parallel to CMake.

[^1]: Correction 22. August 2023: **The framework library himself don't contains third-party libraries**, google test will be used by this project that wraps the framework library. Released packages (which come with version 1.0.0) will don't contain these.