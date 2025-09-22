# 🏗️ Compilador OTX Modular y Defensivo  
**Multilenguaje | Limpio | Automatizado | Escalable**

Hola 👋 soy Martín, y este script está diseñado para ayudarte a compilar el servidor OTX de forma profesional, defensiva y multilenguaje.  
Está pensado para principiantes: no necesitas experiencia previa. Solo sigue los pasos y el script se encargará del resto.  
Si algo falla, te lo dirá con claridad y te dará pistas para corregirlo.

---

## 🔐 Primera ejecución como administrador  
**First-time admin launch | Primeira execução como administrador**

| Idioma | Instrucciones paso a paso |
|--------|----------------------------|
| 🇪🇸 Español | ✅ Si es la **primera vez** que vas a ejecutar el script, necesitas abrir PowerShell como **administrador** para que pueda instalar herramientas como VCPKG y configurar el entorno correctamente.<br><br>**Pasos:**<br>1. Abre el menú inicio de Windows.<br>2. Escribe `PowerShell`.<br>3. Haz clic derecho sobre “Windows PowerShell” y selecciona **“Ejecutar como administrador”**.<br>4. Una vez abierta la ventana, escribe `cd` seguido de un espacio.<br>5. Abre el explorador de archivos, ve a la carpeta donde está el script `compilar.ps1`, haz clic en la barra de dirección y copia la ruta completa.<br>6. Pega esa ruta en PowerShell después de `cd` y presiona Enter.<br>7. Ahora puedes ejecutar el script con:<br>`.\compilar.ps1 -es` |
| 🇺🇸 Inglés | ✅ If this is your **first time** running the script, you need to open PowerShell as **administrator** so it can install tools like VCPKG and configure the environment properly.<br><br>**Steps:**<br>1. Open the Windows Start menu.<br>2. Type `PowerShell`.<br>3. Right-click on “Windows PowerShell” and select **“Run as administrator”**.<br>4. Once the window opens, type `cd` followed by a space.<br>5. Open File Explorer, go to the folder where `compilar.ps1` is located, click the address bar and copy the full path.<br>6. Paste that path into PowerShell after `cd` and press Enter.<br>7. Now run the script with:<br>`.\compilar.ps1 -en` |
| 🇧🇷 Português | ✅ Se esta for a **primeira vez** que você executa o script, é necessário abrir o PowerShell como **administrador** para que ele possa instalar ferramentas como o VCPKG e configurar o ambiente corretamente.<br><br>**Passos:**<br>1. Abra o menu iniciar do Windows.<br>2. Digite `PowerShell`.<br>3. Clique com o botão direito em “Windows PowerShell” e selecione **“Executar como administrador”**.<br>4. Quando a janela abrir, digite `cd` seguido de um espaço.<br>5. Abra o Explorador de Arquivos, vá até a pasta onde está o script `compilar.ps1`, clique na barra de endereço e copie o caminho completo.<br>6. Cole esse caminho no PowerShell após `cd` e pressione Enter.<br>7. Agora execute o script com:<br>`.\compilar.ps1 -pt` |

---

## 🖥️ Ejecuciones futuras  
**Future runs | Execuções futuras**

| Idioma | Cómo abrir el script |
|--------|----------------------|
| 🇪🇸 Español | 1. Abre el **Explorador de archivos** y navega hasta la carpeta donde está `compilar.ps1`.<br>2. Haz **Shift + clic derecho** sobre un espacio vacío.<br>3. Selecciona **“Abrir ventana de PowerShell aquí”**.<br>4. Ejecuta el script con:<br>`.\compilar.ps1 -es` |
| 🇺🇸 Inglés | 1. Open **File Explorer** and go to the folder where `compilar.ps1` is located.<br>2. **Shift + right-click** on an empty space.<br>3. Choose **“Open PowerShell window here”**.<br>4. Run the script with:<br>`.\compilar.ps1 -en` |
| 🇧🇷 Português | 1. Abra o **Explorador de Arquivos** e vá até a pasta onde está `compilar.ps1`.<br>2. Pressione **Shift + clique com o botão direito** em um espaço vazio.<br>3. Escolha **“Abrir janela do PowerShell aqui”**.<br>4. Execute o script com:<br>`.\compilar.ps1 -pt` |

---

## 🌐 Idioma único por ejecución  
**One language per run | Apenas um idioma por execução**

| Idioma | Restricción |
|--------|-------------|
| 🇪🇸 Español | ⚠️ Solo puedes usar **un idioma a la vez**. No combines `-es`, `-en` o `-pt` en la misma ejecución. El script necesita saber qué idioma mostrar. |
| 🇺🇸 Inglés | ⚠️ You can only use **one language at a time**. Do not combine `-es`, `-en`, or `-pt` in the same run. The script needs to know which language to display. |
| 🇧🇷 Português | ⚠️ Você só pode usar **um idioma por vez**. Não combine `-es`, `-en` ou `-pt` na mesma execução. O script precisa saber qual idioma exibir. |

---

## ⚡ ¿Qué es FastMode?  
**What is FastMode? | O que é FastMode?**

| Idioma | Explicación |
|--------|-------------|
| 🇪🇸 Español | `-FastMode` desactiva las pausas visuales (`Start-Sleep`) que se usan para mostrar mensajes paso a paso. Es útil si ya conoces el flujo y quieres que todo se ejecute más rápido. |
| 🇺🇸 Inglés | `-FastMode` disables visual pauses (`Start-Sleep`) used to display step-by-step messages. It’s useful if you already know the flow and want faster execution. |
| 🇧🇷 Português | `-FastMode` desativa as pausas visuais (`Start-Sleep`) usadas para mostrar mensagens passo a passo. É útil se você já conhece o fluxo e quer uma execução mais rápida. |

---

## 📦 Ejemplo completo  
**Full example | Exemplo completo**

```powershell
.\compilar.ps1 -FastMode -es
```

## 📘 Documentación técnica del script  
**Qué hace, por qué lo hace, y cómo está estructurado**

---

### 🇪🇸 Español

| 🧩 Bloque | 🛠️ Qué hace | 🎯 Por qué lo hace |
|----------|-------------|--------------------|
| Parámetros | Define `-FastMode`, `-es`, `-en`, `-pt` | Controla idioma y velocidad |
| Validación de idioma | Verifica que solo se use uno | Evita conflictos en mensajes |
| Encabezado | Muestra bienvenida | Informa que el script está activo |
| Visual Studio | Detecta instalación y módulos | Asegura entorno de compilación |
| Winget y Git | Instala Git si falta | Automatiza dependencias |
| Respaldos | Mueve binarios antiguos | Protege compilaciones previas |
| VCPKG | Instala si no existe | Prepara gestor de dependencias |
| CMake | Genera caché de compilación | Configura entorno técnico |
| MSBuild | Compila y mide duración | Genera binarios finales |
| Binarios | Detecta carpeta de salida | Localiza archivos generados |
| Movimiento | Copia binarios al raíz | Facilita ejecución directa |
| Config.lua | Renombra o preserva | Prepara configuración del servidor |
| Finalización | Muestra duración y archivos | Informa que todo está listo |

---

### 🇺🇸 Inglés

| 🧩 Block | 🛠️ What it does | 🎯 Why it does it |
|---------|------------------|-------------------|
| Parameters | Defines `-FastMode`, `-es`, `-en`, `-pt` | Controls language and execution speed |
| Language check | Ensures only one language is selected | Prevents message conflicts and ensures clarity |
| Header | Displays a welcome message | Confirms the script is active and sets the tone |
| Visual Studio check | Detects installation and required modules | Ensures the build environment is ready |
| Winget & Git check | Installs Git if missing using Winget | Automates dependency setup for beginners |
| Backup routine | Moves existing binaries to a timestamped folder | Protects previous builds and avoids overwriting |
| VCPKG setup | Clones and installs VCPKG if not found | Prepares the dependency manager for CMake |
| CMake cache generation | Configures toolchain and build type | Sets up the compilation environment defensively |
| MSBuild compilation | Runs `cmake --build` and tracks duration | Produces final binaries and measures performance |
| Binary folder detection | Searches for output directories | Locates compiled files regardless of structure |
| Binary relocation | Moves binaries to the root folder | Simplifies server execution for the user |
| Config.lua handling | Renames or preserves config files | Ensures the server has a valid configuration |
| Final messages | Displays summary and cleanup status | Confirms success and guides next steps |

---

### 🇧🇷 Português

| 🧩 Bloco | 🛠️ O que faz | 🎯 Por que faz |
|---------|--------------|----------------|
| Parâmetros | Define `-FastMode`, `-es`, `-en`, `-pt` | Controla idioma e velocidade |
| Verificação de idioma | Garante uso único | Evita conflitos de mensagens |
| Cabeçalho | Exibe boas-vindas | Confirma que o script está ativo |
| Verificação do Visual Studio | Detecta instalação e módulos | Garante ambiente de compilação |
| Winget & Git | Instala Git se necessário | Automatiza dependências |
| Backup | Move binários antigos | Protege compilações anteriores |
| VCPKG | Instala se necessário | Prepara gerenciador de dependências |
| CMake | Gera cache de compilação | Configura ambiente técnico |
| MSBuild | Compila e mede tempo | Gera binários finais |
| Detecção de binários | Localiza pasta de saída | Identifica arquivos gerados |
| Movimento de binários | Copia para a raiz | Facilita execução direta |
| Config.lua | Renomeia ou preserva | Prepara configuração do servidor |
| Finalização | Mostra duração e arquivos | Confirma prontidão para executar |

---

## 🙌 Créditos

Desarrollado por [mattyx14](https://github.com/mattyx14) con enfoque en:

- Modularidad y defensividad técnica  
- Accesibilidad para principiantes  
- Automatización de entornos de compilación  
- Multilenguaje profesional  
- Documentación clara y educativa

Si te sirvió, ⭐ dale una estrella al repo y compártelo con otros devs.  
Este script no solo compila: enseña, protege y escala.

---

<!-- 🔚 Aquí termina la segunda parte del MD. Ya puedes integrarlo completo en tu Wiki. -->
