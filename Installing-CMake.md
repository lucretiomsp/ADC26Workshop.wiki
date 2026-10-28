# Installing CMake

CMake runs on Windows, macOS and Linux, and the same `CMakeLists.txt` works on all three. CMake only generates build files, so each OS also needs a C/C++ compiler.

## Windows

```powershell
winget install Kitware.CMake
```

Other options:
- Official `.msi` installer from https://cmake.org/download/ (enable the "Add CMake to PATH" option).
- Visual Studio's "Desktop development with C++" workload already bundles CMake (available in the Developer Command Prompt).
- `choco install cmake` or `scoop install cmake`.

Compiler: Visual Studio, or the free Build Tools for Visual Studio, with the **Desktop development with C++** workload.

Open a new terminal after installing so `cmake` is on PATH.

## macOS

```bash
brew install cmake
xcode-select --install   # compiler (Apple Clang)
```

Without Homebrew: download the `.dmg` from https://cmake.org/download/, drag CMake.app to Applications, then add the command-line tools:

```bash
sudo "/Applications/CMake.app/Contents/bin/cmake-gui" --install
```

Full Xcode is only needed for `-G Xcode` projects.

## Linux

```bash
sudo apt install cmake build-essential   # Debian / Ubuntu
sudo dnf install cmake gcc-c++ make      # Fedora
sudo pacman -S cmake base-devel          # Arch
```

Distro versions can lag behind. For a recent one: `sudo snap install cmake --classic`, or Kitware's APT repo (https://apt.kitware.com) on Ubuntu.

## Verify and build (any OS)

```bash
cmake --version
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Using both Release flags works with every generator (Make/Ninja read the first, Visual Studio/Xcode the second).

**Tip:** CMake 4.x refuses projects whose `cmake_minimum_required` is below 3.5. For old dependencies, add `-DCMAKE_POLICY_VERSION_MINIMUM=3.5` when configuring.
