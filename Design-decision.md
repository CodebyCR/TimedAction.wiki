## 10. August 2023

- For reasons of stability and more result oriented perspective, will this libaray use [gtest](https://google.github.io/googletest/) in near future. This stands in contrast to the Target  `Independent of third-party libraries` . Unfortunately C++ don't support nativ tests, because of this I see this step as a necessary evil to introduce [TDD](https://en.wikipedia.org/wiki/Test-driven_development). 
- Furthermore, in the near future [bazel](https://bazel.build/) will be supported by this library, parallel to cmake.