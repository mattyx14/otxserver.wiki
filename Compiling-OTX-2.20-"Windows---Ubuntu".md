# Compilar OTX Server 2

Estas instrucciones son para principiantes. El proyecto usa C++14.

## Descargar el proyecto

Abre PowerShell en Windows o una terminal en Linux:

```powershell
git clone --branch otxserv2 https://github.com/mattyx14/otxserver OTX2Git
cd OTX2Git
```

Si ya tienes el proyecto, solo entra en la carpeta donde lo clonaste.

## Windows: Visual Studio clásico

### Instalar programas

Instala **Visual Studio Community 2026**, versión 18.10 o posterior. En el instalador selecciona:

- **Desktop development with C++**
- MSVC v145
- Windows SDK 10.0.26100.0 o compatible
- MSBuild
- C++ CMake tools for Windows

Instala también **Git for Windows**. No instales manualmente Lua, MySQL, MPIR, zlib, Asio ni pugixml: ya están en `sources/otx-windows-sdk`.

### Requisito para ejecutar el binario descargado

Para ejecutar un binario de Windows descargado desde GitHub no necesitas instalar Visual Studio completo, pero sí debes instalar el **Microsoft Visual C++ Redistributable para Visual Studio 2022 o posterior, x64**. Descárgalo desde la página oficial de Microsoft:

<https://aka.ms/vs/17/release/vc_redist.x64.exe>

1. Descarga `vc_redist.x64.exe` desde el enlace oficial.
2. Ejecuta el instalador.
3. Acepta la licencia y selecciona **Install** o **Repair** si ya existe una versión instalada.
4. Reinicia si Windows lo solicita.

Este requisito es para ejecutar el servidor, no para compilarlo. Las compilaciones del proyecto usan `/MT` para incluir el runtime principal de Microsoft dentro del ejecutable, pero algunas bibliotecas DLL de terceros incluidas en el SDK de Windows todavía pueden requerir el runtime redistribuible x64.

### Compilar

1. Abre `sources/msvc/TheOTXServer.sln`.
2. Selecciona `Release` y `x64`.
3. Presiona `Ctrl+Shift+B`.

El ejecutable será `theotxserver.exe` en la raíz del proyecto.

Para recompilar desde cero, selecciona **Build > Clean Solution** y después presiona `Ctrl+Shift+B`.

## Windows: CMake en Visual Studio

1. Abre Visual Studio.
2. Selecciona **File > Open > Folder**.
3. Abre la carpeta raíz del proyecto, no `sources`.
4. Espera a que CMake termine de configurar.
5. Selecciona `windows-release`.
6. Presiona `Ctrl+Shift+B`.

También puedes usar **Developer PowerShell for VS 2026**:

```powershell
cmake --preset windows && cmake --build --preset windows-release --parallel
```

Los dos comandos se ejecutan en orden: el primero configura CMake y el segundo compila el proyecto. Si el primero falla, el segundo no se ejecuta.
La compilación de CMake genera `theotxserver-cmake.exe` en la raíz del proyecto.

## Linux nativo

### Instalar programas

En Ubuntu abre una terminal y ejecuta:

```bash
sudo apt update
sudo apt install -y git build-essential cmake pkg-config \
  lua5.5 liblua5.5-dev libpugixml-dev default-libmysqlclient-dev libgmp-dev
```

Estos paquetes instalan el compilador, CMake y las bibliotecas necesarias. Linux usa Asio desde `sources/otx-linux-sdk` y no usa el SDK Windows.

### Compilar

Desde la raíz del proyecto:

```bash
cmake --preset linux && cmake --build --preset linux-release --parallel
```

Para una compilación limpia:

```bash
cmake --preset linux && cmake --build --preset linux-release --clean-first --parallel
```

## Ubuntu WSL

Abre **Ubuntu** desde el menú Inicio. Ejecuta los comandos dentro de Ubuntu, no en PowerShell. Cambia `/ruta/al/repositorio/OTX2Git` por la ubicación real de tu copia.

```bash
sudo apt update
sudo apt install -y git build-essential cmake pkg-config \
  lua5.5 liblua5.5-dev libpugixml-dev default-libmysqlclient-dev libgmp-dev
cd /ruta/al/repositorio/OTX2Git
cmake --preset wsl-ubuntu && cmake --build --preset wsl-ubuntu-release --parallel
```

Para una compilación limpia:

```bash
cmake --preset wsl-ubuntu && cmake --build --preset wsl-ubuntu-release --clean-first --parallel
```

## Docker: compilación Linux

Docker solo se usa en Linux para compilar. Esta opción no ejecuta el servidor, no instala MariaDB y no requiere Docker Compose. En Windows se deben usar las modalidades de Visual Studio o CMake documentadas anteriormente.

### Requisitos

- Ubuntu Linux de 64 bits.
- Acceso a Internet para descargar Docker y la imagen base de Ubuntu.
- Aproximadamente 4 GB de espacio libre para la imagen y la compilación.
- Permisos de administrador (`sudo`).
- El repositorio descargado en la máquina Linux.

El contenedor instala automáticamente el compilador, CMake, Lua 5.5, pugixml, MySQL/MariaDB client, GMP y pkg-config. No necesitas instalar esas dependencias de compilación fuera del contenedor.

### Instalar Docker en Ubuntu

Abre una terminal de Ubuntu y ejecuta:

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
```

Comprueba que Docker está funcionando:

```bash
sudo docker --version
sudo docker run --rm hello-world
```

Si quieres ejecutar Docker sin escribir `sudo` en cada comando, agrega tu usuario al grupo `docker`:

```bash
sudo usermod -aG docker "$USER"
```

Cierra la terminal, abre una nueva y comprueba:

```bash
docker --version
docker run --rm hello-world
```

### Compilar

Desde la raíz del proyecto, donde están `Dockerfile` y `CMakeLists.txt`, ejecuta:

```bash
docker build --tag otxserver-builder . && \
docker create --name otxserver-builder-output otxserver-builder && \
docker cp otxserver-builder-output:/src/theotxserver ./theotxserver-docker && \
docker rm otxserver-builder-output
```

Docker descargará Ubuntu, instalará el compilador y las bibliotecas Linux, y ejecutará la compilación CMake dentro del contenedor. Una compilación correcta termina con:

```text
[100%] Built target theotxserver
```

El archivo `theotxserver-docker` es el binario Linux compilado. Docker se usa únicamente como entorno de compilación.

## Resultado

Una compilación correcta termina con:

```text
[100%] Built target theotxserver
```

### Nombres de los binarios generados

- Visual Studio tradicional en Windows: `theotxserver.exe`
- CMake en Windows: `theotxserver-cmake.exe`
- CMake en Linux o WSL: `theotxserver`
- CMake mediante Docker: `theotxserver-docker` después de ejecutar el comando de copia indicado anteriormente.

## Ejecutar

Windows PowerShell, compilación tradicional de Visual Studio:

```powershell
.\theotxserver.exe
```

Windows PowerShell, compilación CMake:

```powershell
.\theotxserver-cmake.exe
```

Linux o WSL:

```bash
./theotxserver
