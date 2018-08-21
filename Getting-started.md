Here are the first steps in starting a new project that uses RLLib. Note that even though the PC version of Rayman Legends is exclusive to Windows, this library is completely **platform independent** and can be built on different systems. The only limitation is that functions that launch the game will fail at runtime on a non-Windows system.

## Building the library

The first step is to build the library. In order do that, you will need the following tools.
- Any C++ compiler supporting the C++17 standard.
- [CMake](https://cmake.org/), the build script generator.
- [Conan](https://conan.io/), the package manager.

First, download the source code from the [latest release](https://github.com/olybri/rllib/releases/latest) on your computer. Open a terminal and navigate to the directory where you want the library to be built (it can be the same as the one which contains the source code). Run the following command to install the dependencies and generate the build scripts:
```bash
cmake path/to/source
```
> **Note**: You must specify the right path to directory that you just downloaded.

Once done, you can build the library by running the following command:
```bash
cmake --build . --target rl
```
If everything went well, you will find the compiled library in the *lib* subdirectory. This is the file that you will need to link to your program.

## Creating a CMake project

To create an application that uses RLLib, you must link both the compiled library and *zlib*. If you are building your project with CMake, you can write a *CMakeLists.txt* file that looks like this:
```cmake
cmake_minimum_required(VERSION 3.12)
project(my_project)

set(CMAKE_CXX_STANDARD 17)

include_directories(path/to/rllib/include)
link_directories(path/to/rllib/lib)

add_executable(my_app main.cpp)
target_link_libraries(my_app rl z)
```
> **Note**: You must specify the right path to the *include* directory (which is in the source code directory that you downloaded before) as well as the path to the *lib* directory according to where you have built the library.

To make sure that everything works fine, you can create the following *main.cpp* file:
```cpp
#include <rllib/game/Game.hpp>
#include <iostream>

int main()
{
    rl::Game game("path/to/Rayman Legends.exe");

    auto scene = game.getScene("world/home/level/home.isc");
    std::cout << "home has " << scene.entityCount() << " entities" << std::endl;
}
```
> **Note**: You must specify the right path to the Rayman Legends application.

You can now build and run your application. If everything went well, you should see the following result (unless the home scene has already been modified):
```
home has 111 entities
```
