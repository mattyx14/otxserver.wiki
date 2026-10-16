# Build OTX Server 2

These instructions are written for beginners. The project uses C++14.

## Download the project

Open PowerShell on Windows or a terminal on Linux:

```powershell
git clone --branch otxserv2 https://github.com/mattyx14/otxserver "<server-folder>"
cd "<server-folder>"
```

If you already have the project, change to the directory where it was cloned.

## Related documentation

- [MyAAC and database setup](MYAAC.md)
- [Login Server and multiworld setup](LOGIN_SERVER.md)

## Platform and processor compatibility

The server is built and distributed only for 64-bit platforms:

- Windows x64.
- Linux x86-64.
- Ubuntu x86-64 through WSL.

There is no supported 32-bit configuration.

The server requires an x64 processor with **SSE2** support. The same binary can run on compatible SSE2 processors and can use additional instructions when available. Do not compile with `-march=native` when distributing the binary to other computers.

A new server should use a multi-core x64 processor. Older x64 SSE2 processors remain supported, although encryption may be slower.

## Windows: Visual Studio and CMake

### Install the tools

Install **Visual Studio Community 2026**, version 18.10 or later. Select these workloads and components:

- **Desktop development with C++**
- MSVC v145
- Windows SDK 10.0.26100.0 or compatible
- MSBuild
- C++ CMake tools for Windows

Also install **Git for Windows**. Do not install Lua, MySQL, MPIR, zlib, Asio, or pugixml manually; the Windows SDK is located in `sources/otx-windows-sdk`.

The Windows SDK includes updated libraries built for `x64-windows-static`: Asio 1.32.0, Lua 5.5.1, MPIR 3.0.0, pugixml 1.16, and zlib 1.3.2. The project links zlib as `zlibstat.lib` because `libmariadbclient.lib` requires its compression symbols; these libraries do not need to be installed separately.

### Requirement for running a downloaded binary

To run a Windows binary downloaded from GitHub, you do not need the full Visual Studio installation, but you must install the **Microsoft Visual C++ Redistributable for Visual Studio 2022 or later, x64**. Download it from the official Microsoft page:

<https://aka.ms/vs/17/release/vc_redist.x64.exe>

1. Download `vc_redist.x64.exe` from the official link.
2. Run the installer.
3. Accept the license and select **Install** or **Repair** if a version is already installed.
4. Restart Windows if requested.

This requirement applies to running the server, not building it. Project builds use `/MT` to include the main Microsoft runtime in the executable, but some third-party DLLs included in the Windows SDK may still require the x64 redistributable runtime.

Choose one of these two ways to open the project:

- **CMake:** select **File > Open > Folder** and open the installation root
  containing `CMakeLists.txt` and `CMakePresets.json`. Do not open only the
  `sources` folder.
- **Traditional build:** select **File > Open > Project/Solution** and open
  `sources/msvc/TheOTXServer.sln`.

For CMake, wait for configuration to finish, select `windows-release`, and press
`Ctrl+Shift+B`.

For the traditional solution, select the `Release` configuration, the `x64`
platform, and press `Ctrl+Shift+B`.

You can also use **Developer PowerShell for VS 2026**:

```powershell
cmake --preset windows && cmake --build --preset windows-release --parallel
```

The commands run in order: the first configures CMake and the second builds the
project. If the first command fails, the second command is not run.
CMake generates `theotxserver-cmake.exe` directly in the repository root.
The `build/windows-all-static/` directory contains the intermediate CMake and
Visual Studio files.

## Traditional Makefile compilation

The traditional method uses a `Makefile` and is intended for Linux or WSL environments. Run these commands from the repository root, where the `Makefile` is located:

```bash
make clean
make -j"$(nproc)"
```

- `make clean` removes previous object files and build output.
- `make -j"$(nproc)"` compiles using all available processor threads.

If your checkout does not contain a `Makefile`, use the CMake instructions instead. Do not create or modify generated build files to restore this method; the current repository uses CMake as its maintained build system.

## Native Linux

### Install the tools

On Ubuntu, open a terminal and run:

```bash
sudo apt update
sudo apt install -y git build-essential cmake pkg-config \
  lua5.5 liblua5.5-dev libpugixml-dev default-libmysqlclient-dev libgmp-dev
```

Linux uses Asio from `sources/otx-linux-sdk` and does not use the Windows SDK.

### Build

From the repository root:

```bash
cmake --preset linux && cmake --build --preset linux-release --parallel
```

For a clean build:

```bash
cmake --preset linux && cmake --build --preset linux-release --clean-first --parallel
```

## Local Ubuntu

These instructions are for Ubuntu installed directly on a physical computer or virtual machine. Open an Ubuntu terminal, not PowerShell. Run the commands from the repository root, where `CMakeLists.txt` and `CMakePresets.json` are located.

Install the build tools and dependencies:

```bash
sudo apt update
sudo apt install -y git build-essential cmake pkg-config \
  lua5.5 liblua5.5-dev libpugixml-dev default-libmysqlclient-dev libgmp-dev
```

Change to the repository. Replace the path with the actual location of your copy:

```bash
cd "/path/to/repository/<server-folder>"
```

Configure the native Linux preset and build in Release mode:

```bash
cmake --preset linux
cmake --build --preset linux-release --parallel
```

To perform a clean build that removes previous objects before compiling:

```bash
cmake --preset linux
cmake --build --preset linux-release --clean-first --parallel
```

The generated binary is located at `build/linux/theotxserver`. A successful build ends with:

```text
[100%] Built target theotxserver
```

## Ubuntu WSL

Open **Ubuntu** from the Start menu. Run the commands inside Ubuntu, not PowerShell. If the repository is stored on Windows, use the mounted path `/mnt/c/Users/<user>/<server-folder>` and replace the placeholders with the actual location.

```bash
sudo apt update
sudo apt install -y git build-essential cmake pkg-config \
  lua5.5 liblua5.5-dev libpugixml-dev default-libmysqlclient-dev libgmp-dev
cd "/mnt/c/Users/<user>/<server-folder>"
cmake --preset wsl-ubuntu && cmake --build --preset wsl-ubuntu-release --parallel
```

For a clean build:

```bash
cmake --preset wsl-ubuntu && cmake --build --preset wsl-ubuntu-release --clean-first --parallel
```

## Docker Linux build

Docker is used only to build on Linux. This option does not run the server, install MariaDB, or require Docker Compose. On Windows, use the Visual Studio or CMake methods documented above.

### Requirements

- 64-bit Ubuntu Linux.
- Internet access to download Docker and the Ubuntu base image.
- Approximately 4 GB of free space for the image and build.
- Administrator privileges (`sudo`).
- The repository cloned on the Linux machine.

The container automatically installs the compiler, CMake, Lua 5.5, pugixml, the MySQL/MariaDB client, GMP, and pkg-config. You do not need to install these build dependencies outside the container.

### Install Docker on Ubuntu

Open an Ubuntu terminal and run:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Verify that Docker is running:

```bash
sudo docker --version
sudo docker run --rm hello-world
```

To run Docker without typing `sudo` for every command, add your user to the `docker` group:

```bash
sudo usermod -aG docker "$USER"
```

Close the terminal, open a new one, and verify the installation:

```bash
docker --version
docker run --rm hello-world
```

### Build

From the project root, where `Dockerfile` and `CMakeLists.txt` are located, run:

```bash
docker build --tag otxserver-builder . && \
docker create --name otxserver-builder-output otxserver-builder && \
docker cp otxserver-builder-output:/src/theotxserver ./theotxserver-docker && \
docker rm otxserver-builder-output
```

Docker downloads Ubuntu, installs the compiler and Linux libraries, and runs the CMake build inside the container. A successful build ends with:

```text
[100%] Built target theotxserver
```

The `theotxserver-docker` file is the compiled Linux binary. Docker is used only as a build environment.

## Build result

A successful build ends with:

```text
[100%] Built target theotxserver
```

### Generated binary names

- CMake on Windows: `theotxserver-cmake.exe` in the repository root.
- CMake on Linux or WSL: `theotxserver` in the repository root.
- CMake through Docker: `theotxserver-docker` after running the copy command above.

## Run the server

After building, see [LOGIN_SERVER.md](LOGIN_SERVER.md) to start the Login Server
and worlds on Windows, Linux, or WSL.
