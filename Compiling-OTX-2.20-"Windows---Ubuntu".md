# Compilar OTX Server 2

Esta guía usa los métodos más sencillos para principiantes:

- **Windows:** Visual Studio.
- **Ubuntu o WSL:** `make`.

El proyecto usa **C++14** y genera el ejecutable en la raíz del repositorio.

## Obtener el proyecto

```bash
git clone --branch otxserv2 --single-branch --depth 1 https://github.com/mattyx14/otxserver.git
cd otxserver
```

## Windows

1. Instala **Visual Studio Community 2026** con la carga de trabajo **Desktop development with C++**.
2. Abre `sources\msvc\TheOTXServer.sln` en Visual Studio.
3. Selecciona la configuración **Release** y la plataforma **x64**.
4. Usa **Build > Rebuild Solution**.

El ejecutable generado es:

```text
theotxserver.exe
```

Las dependencias de Windows ya están incluidas en `sources/otx-windows-sdk`. No necesitas instalar Lua, MySQL, Asio ni usar vcpkg.

### Compilar desde terminal en Windows

Abre **Developer PowerShell for VS 2026** en la raíz del repositorio y ejecuta:

```powershell
msbuild sources\msvc\TheOTXServer.sln /p:Configuration=Release /p:Platform=x64 /m
```

## Ubuntu o WSL

> En WSL, abre la terminal de Ubuntu. Las dependencias se instalan dentro de Ubuntu, no en PowerShell.

### 1. Instalar requisitos

Ejecuta una sola vez:

```bash
sudo apt update
sudo apt install -y git build-essential pkg-config curl tar ca-certificates \
  lua5.5 liblua5.5-dev libxml2-dev default-libmysqlclient-dev libgmp-dev
```

Esto instala el compilador C++, `make` y las bibliotecas requeridas: Lua 5.5, libxml2, MySQL/MariaDB y GMP.

### 2. Compilar

Abre una terminal de Ubuntu, entra en la carpeta del proyecto que clonaste y escribe estos comandos, uno por uno:

```bash
cd sources
make -j"$(nproc)" STRIP_ON_SUCCESS=0
```

- `cd sources` entra a la carpeta `sources` del proyecto.
- `make -j"$(nproc)" STRIP_ON_SUCCESS=0` inicia la compilación y usa todos los núcleos disponibles del procesador para terminar más rápido.

Si acabas de clonar el proyecto, primero entra a su carpeta. Por ejemplo:

```bash
cd otxserver
cd sources
make -j"$(nproc)" STRIP_ON_SUCCESS=0
```

Asio ya está incluido en el repositorio, en `sources/otx-linux-sdk/asio`. El `Makefile` lo detecta y usa automáticamente; no necesitas instalarlo ni descargarlo por separado.

El ejecutable generado es:

```text
theotxserver
```

El resultado correcto termina con:

```text
-----------[Successful compilation]-----------
```

### Limpiar y recompilar

```bash
cd sources
make clean
make -j"$(nproc)" STRIP_ON_SUCCESS=0
```

## Ejecutar el servidor

Ejecuta el binario desde la raíz del repositorio, donde están `data` y `config.lua`.

```powershell
.\theotxserver.exe
```

```bash
./theotxserver
```

> El mensaje sobre `libtcmalloc_minimal` es informativo. El servidor se compila correctamente sin esa biblioteca.
