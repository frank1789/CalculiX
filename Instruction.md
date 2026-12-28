## Apple



1. Install libomp via Homebrew

Install LLVM's OpenMP runtime library using Homebrew:

```bash
brew install libomp
```

Homebrew installs libomp as keg-only so it does not conflict with system libraries. 
Find its installation path (typically `/opt/homebrew/opt/libomp` on **Apple Silicon** or `/usr/local/opt/libomp` on **Intel**) with:

```bash
brew --prefix libomp
```

2. Configure CMakeList.txt automatically:

```cmake
if(APPLE AND CMAKE_C_COMPILER_ID MATCHES "AppleClang")
  execute_process(
    COMMAND brew --prefix libomp
    OUTPUT_VARIABLE LIBOMP_PREFIX
    OUTPUT_STRIP_TRAILING_WHITESPACE
  )
  set(OpenMP_C_FLAGS "-Xpreprocessor -fopenmp -I${LIBOMP_PREFIX}/include" CACHE STRING "" FORCE)
  set(OpenMP_C_LIB_NAMES "omp" CACHE STRING "" FORCE)
  set(OpenMP_CXX_FLAGS "-Xpreprocessor -fopenmp -I${LIBOMP_PREFIX}/include" CACHE STRING "" FORCE)
  set(OpenMP_CXX_LIB_NAMES "omp" CACHE STRING "" FORCE)
  set(OpenMP_omp_LIBRARY "${LIBOMP_PREFIX}/lib/libomp.dylib" CACHE FILEPATH "" FORCE)
endif()
```