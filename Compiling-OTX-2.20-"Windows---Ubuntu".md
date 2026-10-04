# Compilar OTX Server 2 con CMake

CMake es la única ruta oficial de compilación. El proyecto usa C++14, Unity Build y genera `theotxserver` en la raíz.

## Windows: Visual Studio 2026

Instala Visual Studio Community 2026 con **Desktop development with C++**. Las dependencias están incluidas en `sources/otx-windows-sdk`.

En **Developer PowerShell for VS 2026**, desde la raíz:

```powershell
cmake --preset windows
cmake --build --preset windows-release --parallel
```

Clean Build:

```powershell
cmake --preset windows
cmake --build --preset windows-release --clean-first --parallel
```

Genera `theotxserver.exe` en la raíz usando Release x64, C++14 y `/MT`.

## Linux nativo

En Ubuntu/Linux instala los requisitos:

```bash
sudo apt update
sudo apt install -y git build-essential cmake pkg-config \
	lua5.5 liblua5.5-dev libpugixml-dev default-libmysqlclient-dev libgmp-dev
```

No se instala libxml2. Linux/WSL usa pugixml del paquete oficial `libpugixml-dev` y Asio usa `sources/otx-linux-sdk/asio`.

Desde la raíz:

```bash
cmake --preset linux
cmake --build --preset linux-release --parallel
```

Clean Build:

```bash
cmake --preset linux
cmake --build --preset linux-release --clean-first --parallel
```

## Ubuntu WSL

Ejecuta dentro de Ubuntu WSL, no en PowerShell:

```bash
sudo apt update
sudo apt install -y git build-essential cmake pkg-config \
	lua5.5 liblua5.5-dev libpugixml-dev default-libmysqlclient-dev libgmp-dev
cd /mnt/c/Users/Martin/Desktop/OTX2Git
cmake --preset wsl-ubuntu
cmake --build --preset wsl-ubuntu-release --parallel
```

Clean Build:

```bash
cmake --preset wsl-ubuntu
cmake --build --preset wsl-ubuntu-release --clean-first --parallel
```

El binario queda en `/mnt/c/Users/Martin/Desktop/OTX2Git/theotxserver`.

## Verificar Unity Build

La salida debe incluir:

```text
Unity/unity_core_cxx.cxx.o
Unity/unity_iologindata_cxx.cxx.o
Unity/unity_iomapserialize_cxx.cxx.o
```

En Windows aparecerán `unity_core_cxx.cxx`, `unity_iologindata_cxx.cxx`, `unity_iomapserialize_cxx.cxx` y `pugixml.cpp`.
En Linux/WSL no debe aparecer ninguna ruta `sources/otx-windows-sdk`; pugixml se compila desde el paquete del sistema.

La compilación correcta termina con:

```text
[100%] Built target theotxserver
```

Para compilación incremental usa `cmake --build --preset linux-release --parallel` sin `--clean-first`. Usa `--clean-first` después de cambiar CMake, Unity o el SDK.

## Ejecutar el servidor

Desde la raíz, donde están `data` y `config.lua`:

Windows PowerShell:

```powershell
.\theotxserver.exe
```

Linux o WSL:

```bash
./theotxserver
```
