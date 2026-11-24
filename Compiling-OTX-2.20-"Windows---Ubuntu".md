# Build OTX Server 2

This guide explains how to build the server on Windows, native Linux and Ubuntu in WSL. Run the commands from the repository root unless a step says otherwise. CMake is the official build path; a traditional Windows solution and a legacy Linux Makefile are also included.

## Download the repository

Open PowerShell on Windows or a terminal on Linux, and type:

```text
git clone --branch otxserv2 --single-branch https://github.com/mattyx14/otxserver.git
cd otxserver
```

The first command downloads the `otxserv2` branch. The second enters the repository root, which contains `CMakeLists.txt`, `config.lua` and `data`.

## Windows requirements

Install Visual Studio Community 2026 with the desktop development workload, MSVC v145 x64 tools, CMake tools and a compatible Windows 11 SDK. Install Git for Windows. The Windows dependencies, including standalone Asio 1.32.0, Lua 5.5, pugixml 1.16, MariaDB Connector/C, MPIR and zlib, are supplied under `sources\otx-windows-sdk`; do not prepare Asio separately.

The Windows builds use `/MT` for the Microsoft runtime. This does not imply that every possible third-party runtime dependency is embedded in the executable.

### Windows: CMake from a terminal

Open **Developer PowerShell for VS 2026**, change to the repository root and type:

```powershell
cmake --preset windows
cmake --build --preset windows-release --clean-first --parallel
```

The first command configures the Windows x64 build in `build\windows-all-static`. The second removes the previous build outputs and compiles Release in parallel. The executable is `theotxserver-cmake.exe` in the repository root. For Debug, use `cmake --build --preset windows-debug --parallel` after configuration; the output is `theotxserver-cmake-debug.exe`.

### Windows: CMake in Visual Studio

1. Open Visual Studio and choose **File > Open > Folder**.
2. Select the repository root, not just the `sources` directory.
3. Wait for CMake configuration to finish.
4. Select `windows-release` and choose **Build > Build All** or press `Ctrl+Shift+B`.

This produces the CMake executable described above. Configuration errors must be resolved before building.

### Windows: traditional Visual Studio solution

Open `sources\msvc\TheOTXServer.sln`, select `Release` and `x64`, then choose **Build > Rebuild Solution**. The result is `theotxserver.exe` in the repository root.

Alternatively, in Developer PowerShell from the repository root, run:

```powershell
msbuild .\sources\msvc\TheOTXServer.sln /t:Rebuild /p:Configuration=Release /p:Platform=x64 /m
```

This rebuilds the traditional solution with the static Microsoft runtime. For Debug, select `Debug|x64` in the IDE or change `Configuration=Release` to `Configuration=Debug` in the command.

## Linux and Ubuntu in WSL requirements

Use an Ubuntu terminal, including the Ubuntu terminal inside WSL. Install the build tools and system packages:

```bash
sudo apt update
sudo apt install -y git build-essential cmake pkg-config \
  lua5.5 liblua5.5-dev libpugixml-dev default-libmysqlclient-dev libgmp-dev
```

The Lua 5.5 development packages must be available in the configured Ubuntu repositories. Linux uses system libraries and the bundled standalone Asio 1.32.0 headers at `sources/otx-linux-sdk/asio/include`; it does not use the Windows SDK.

Check the required package metadata before configuring:

```bash
pkg-config --modversion lua5.5
pkg-config --modversion pugixml
pkg-config --modversion mysqlclient
pkg-config --modversion gmp
```

If a package cannot be found, install its development package or correct the system's `pkg-config` configuration. If bundled Asio is missing, restore the repository's Linux SDK before configuring; CMake does not download it.

### Native Linux: CMake

In the Linux terminal, change to the repository root and run:

```bash
cmake --preset linux
cmake --build --preset linux-release --clean-first --parallel
```

The first command configures `build/linux`; the second removes previous build outputs and compiles Release. The executable is `theotxserver` in the repository root.

### Ubuntu in WSL: CMake

Open Ubuntu from the Windows Start menu. If the repository is on a Windows drive, use its actual mounted path, for example:

```bash
cd "/mnt/c/Users/<user>/<repository-folder>"
```

Replace both placeholders with your own directory names. From the repository root, run:

```bash
cmake --preset wsl-ubuntu
cmake --build --preset wsl-ubuntu-release --clean-first --parallel
```

The first command configures `build/wsl-ubuntu`; the second cleans and builds Release. Run these commands inside Ubuntu, not in PowerShell. The executable is `theotxserver` in the repository root.

### Legacy Linux Makefile

A traditional `sources/Makefile` is present for existing workflows, but CMake is the official path. With the Linux dependencies and bundled Asio already installed, its default build can be run from the repository root:

```bash
make --directory=sources clean
make --directory=sources
```

The first command removes the Makefile's previous objects and its `theotxserver` output; the second compiles the default Release build. The optional allocator settings below are documented for CMake and the traditional Windows solution, not this legacy Makefile.

## Optional pooled allocator

An allocator manages memory requested by the server while it is running. This optional allocator works the same way on Windows, Linux and WSL: it keeps a limited number of freed small memory blocks so they can be reused instead of requesting new blocks from the system each time. Larger blocks are returned to the system when freed. The operating system releases the cached memory when the server exits; retaining this bounded cache while it runs is intentional.

Reusing memory may reduce allocation overhead, but it does not guarantee better performance. Measure it with your own server workload before deciding whether to use it. It affects allocations made through the server's global allocation operators, not every allocation made by external libraries.

The allocator is **disabled by default**, preserving the existing allocation behavior. This is a build-time option, not a setting in `config.lua`: changing it requires configuring and rebuilding the server. `OTX_ALLOCATOR_H` is the activation definition used by the build.

### When and how to try it

Leave the allocator disabled if your server runs well or you have not measured an allocation-related performance problem. Consider testing it when a busy server repeatedly creates and removes many objects, handles frequent messages, or runs large fights with many players and monsters. These situations do not necessarily mean the allocator will help.

To compare it safely on Windows, Linux or WSL:

1. Use a separate test environment with its own database and configuration; do not experiment with your live world or start two servers on the same ports.
2. Build with the allocator **off**, start the test server, and repeat a representative scenario, such as a busy fight. Record CPU usage, memory usage and any noticeable delays. On Windows, Task Manager can show CPU and memory; on Linux or WSL, use a system monitor such as `top`.
3. Stop the test server. Follow the appropriate **ON** build commands below, then start the test server again. Repeat the same scenario for a similar amount of time with a comparable number of players and monsters.
4. Compare the results. Keep the allocator enabled only if the improvement is repeatable and the server remains stable. If performance is unchanged or worse, or problems appear, rebuild with it **off** using the instructions below.

The allocator keeps some memory cached until the process exits, so memory usage alone does not establish a leak or an improvement. The current executable is not changed until you rebuild it with the chosen setting.

### Build with the allocator

To enable it for Windows CMake, run from the repository root in Developer PowerShell:

```powershell
cmake --preset windows -DOTX_POOL_ALLOCATOR=ON
cmake --build --preset windows-release --clean-first --parallel
```

For the traditional Windows solution, run from the repository root in Developer PowerShell:

```powershell
msbuild .\sources\msvc\TheOTXServer.sln /t:Rebuild /p:Configuration=Release /p:Platform=x64 /p:OTXPoolAllocator=true /m
```

To enable it for native Linux, run from the repository root in a Linux terminal:

```bash
cmake --preset linux -DOTX_POOL_ALLOCATOR=ON
cmake --build --preset linux-release --clean-first --parallel
```

For Ubuntu in WSL, run from the repository root inside Ubuntu:

```bash
cmake --preset wsl-ubuntu -DOTX_POOL_ALLOCATOR=ON
cmake --build --preset wsl-ubuntu-release --clean-first --parallel
```

Each CMake build directory retains its own setting. To return to the default allocator, repeat the appropriate configure command with `-DOTX_POOL_ALLOCATOR=OFF`, then run its clean build command. For the traditional Windows solution, omit `OTXPoolAllocator` or set it to `false` and rebuild.

The allocator was compiled and tested on Windows; its Linux and WSL builds have not yet been validated.

## Running the server

Run the server from the repository root so it can locate `config.lua` and `data`. Configure the database and world settings first. See [the Login Server guide](docs/LOGIN_SERVER.md) for startup instructions. On Windows, the Login Server manages world startup.

## Troubleshooting

- **CMake selects a Linux generator on Windows:** open Developer PowerShell and use the `windows` preset. Do not run Linux or WSL presets from PowerShell.
- **Lua 5.5 or another package is missing on Linux:** install the corresponding development package and check it with `pkg-config` inside the same Linux or WSL environment.
- **Asio is missing on Linux:** restore `sources/otx-linux-sdk/asio/include` from the repository; do not point Linux at the Windows SDK.
- **`data` or `config.lua` cannot be found:** start the server from the repository root.
- **Database connection fails:** building does not require a running database, but running the server requires a configured MySQL or MariaDB instance.

For more details, see [the extended build guide](docs/BUILD.md).
