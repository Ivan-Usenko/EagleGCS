# EagleGCS

Software complex for data mining and autonomous navigation of unmanned systems.

EagleGCS is a desktop Ground Control Station for drones running ArduPilot. It is written in C++ and uses CMake for builds and vcpkg for dependencies.

## Development setup

CMake 3.20 or newer is required.

### Windows

1. Install [Git](https://git-scm.com/), [VS Code](https://code.visualstudio.com/) and [MSYS2](https://www.msys2.org/).
2. In the **MSYS2 UCRT64** terminal, install the build tools:

   ```bash
   pacman -S mingw-w64-ucrt-x86_64-toolchain mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja
   ```

3. Add `C:\msys64\ucrt64\bin` to your `PATH`.
4. Install vcpkg (PowerShell):

   ```powershell
   git clone https://github.com/microsoft/vcpkg C:\vcpkg
   C:\vcpkg\bootstrap-vcpkg.bat
   setx VCPKG_ROOT C:\vcpkg
   setx VCPKG_DEFAULT_TRIPLET x64-mingw-dynamic
   setx VCPKG_DEFAULT_HOST_TRIPLET x64-mingw-dynamic
   ```

5. Restart your terminal and VS Code, then clone and build:

   ```bash
   git clone <repository-url> EagleGCS
   cd EagleGCS
   cmake --preset debug
   cmake --build --preset debug
   ```

### Linux (Ubuntu / Pop!_OS)

1. Install [VS Code](https://code.visualstudio.com/).
2. Install the build tools:

   ```bash
   sudo apt install git curl zip unzip tar build-essential pkg-config gdb cmake ninja-build
   ```

3. Install vcpkg:

   ```bash
   git clone https://github.com/microsoft/vcpkg ~/vcpkg
   ~/vcpkg/bootstrap-vcpkg.sh
   echo 'export VCPKG_ROOT="$HOME/vcpkg"' >> ~/.bashrc
   source ~/.bashrc
   ```

4. Clone and build:

   ```bash
   git clone <repository-url> EagleGCS
   cd EagleGCS
   cmake --preset debug
   cmake --build --preset debug
   ```

### VS Code

1. Install the **C/C++** and **CMake Tools** extensions.
2. Open the project folder.
3. Run **CMake: Select Configure Preset** and choose `debug`.
4. Press `F7` to build.