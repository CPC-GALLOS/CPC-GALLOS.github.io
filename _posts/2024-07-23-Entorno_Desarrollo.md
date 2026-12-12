---
title: Entorno de Desarrollo
description: Para la programación competitiva en C++
date: 2024-07-23 7:00:00 +/-TTTT
categories: [Club]
author: ArielParra 
tags: [recomendaciones,C++,compiladores]
pin: true
mermaid: false
image: /assets/img/posts/Entorno_Desarrollo/cs50dev.png
---

__Tabla de Contenidos:__
* TOC
{:toc} 


> No tenemos guías específicas de **Linux** porque varía según la distribución, pero usualmente tendrás menos problemas en sistemas operativos basados en Linux. Ante cualquier duda, puedes contactar a [{{ site.data.authors.ArielParra.name }}](<{{ site.data.authors.ArielParra.url }}>).
{: .prompt-info }

## Conectar <i class="fa-brands fa-git-alt"></i> Git con <i class="fa-brands fa-github"></i> GitHub

> **Recomendamos** guardar todos tus proyectos y códigos en GitHub como portafolio de evidencias.
{: .prompt-tip }

1. Primero crearemos una cuenta de GitHub <https://github.com/signup> 
1. Después creamos un repositorio (proyecto) en  <https://github.com/new>
1. Luego descargamos git desde la página oficial <https://git-scm.com/downloads> o con el gestor de paquetes de cada sistema operativo
    - En <i class="fa-brands fa-microsoft"></i> Windows en ![powershell logo](https://nattia.com/wp-content/uploads/2024/04/Servicios-de-PowerShell.png){: w="15" h="15" } Powershell con el comando: 
    ```powershell
    winget update ; winget install -e --id Git.Git
    ```
    - En <i class="fa-brands fa-apple"></i> MacOs con el gestor de paquetes ![homebrew logo](https://brew.sh/assets/img/homebrew.svg){: w="10" h="10" } [homebrew](https://brew.sh/):
    ```zsh
    brew update && brew install git
    ``` 
    - En <i class="fa-brands fa-android"></i> Android con la terminal <i class="fa-solid fa-terminal"></i> [termux](https://termux.dev/en/) y el comando: 
    ```bash
    pkg update && pkg install git
    ```
    - En <i class="fa-brands fa-apple"></i> iOS/iPadOS:
        - ![a-Shell logo](https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/30/1d/6b/301d6b52-6d27-6897-5acc-e8b01e1152f4/Placeholder.mill/400x400bb-75.webp){: w="15" h="15" } **[a-Shell](https://apps.apple.com/es/app/a-shell/id1473805438) (Recomendado)**: incluye `lg2` (libgit2) de forma nativa sin instalar paquetes adicionales y permite trabajar directamente sobre tus carpetas en la app ![Files logo](https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/42/fb/9f/42fb9f8e-768b-4b7a-155b-660ed2d52fd0/Placeholder.mill/400x400bb-75.webp){: w="15" h="15" } [Archivos (Files)](https://apps.apple.com/mx/app/archivos/id1232058109). Se recomienda crear un alias de `lg2` hacia `git` ejecutando:
        ```bash
        echo 'alias git="lg2"' >> ~/Documents/.profile
        source ~/Documents/.profile
        ```
        - ![ish logo](https://ish.app/assets/icon.png){:  w="15" h="15" } **[ish](https://ish.app/)**: con los comandos:
        ```bash
        apk update 
        apk add git openssh
        ssh-keygen -A
        ```

2. Si se esta en Windows, revisa qué este actualizado, si no  esta en la ultima versión, comprobamos que esta instalado el cliente de [OpenSSH](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui).
3. En una terminal creamos nuestro usuario local de git (es opcional que los datos sean iguales a los de GitHub) con los comandos:
``` bash
git config --global user.name "Usuario"
```
```bash
git config --global user.email "correo@ejemplo.com" 
```

1. comprobamos nuestros datos con el comando:
```bash
 git config --list
 ```

1. En la misma terminal creamos una llave pública de ssh:
```bash
ssh-keygen -t ed25519 -C "correo@ejemplo.com"
```

1. Copiamos los datos del archivo generado en Windows en la ruta: `C:\Users\%USERNAME%\.ssh\id_ed25519.pub`{: .filepath} (para Windows tiene el icono de Microsoft Publisher ![Microsoft publisher logo](https://upload.wikimedia.org/wikipedia/commons/f/fb/Microsoft_Office_Publisher_%282019-present%29.svg){: w="15" h="15" } y se puede abrir con el bloc de notas), para los demás sistemas operativos suele estar en `~/.ssh/id_ed25519.pub`{: .filepath}, y lo conectamos con nuestra cuenta de GitHub a través de <https://github.com/settings/ssh/new>, dándole un nombre (puede ser el modelo de tu dispositivo) y pegando los datos copiados (llave).
2. Por último descargamos nuestro repositorio, en una terminal navega hacia tu carpeta de destino, yo recomiendo la carpeta de Documentos (Documents) o Escritorio (Desktop).

> Mucho ojo 👁️ en Windows, estas carpetas suelen estar bajo `C:\Users\%USERNAME%\One Drive\`{: .filepath}
{: .prompt-warning }
```bash
git clone git@github.com:"Usuario de GitHub"/"Proyecto".git
```

Una vez ya tengamos conectada nuestra cuenta y hayamos descargado el proyecto, los tres comandos principales de git que usaremos en la terminal son:
```bash
git commit -m "mensaje del commit" # cambios locales a "pushear"
git push # pusheas los cambios junto con el commit hacia GitHub
git pull # descargas los cambios actuales desde GitHub
```

## <i class="fa-solid fa-globe"></i> Compiladores en línea (Online)
La ventaja de usar un IDE en línea es la disponibilidad en cualquier dispositivo, la desventaja evidentemente es que al no tener conexión a internet no puedes utilizarlo aparte de que en algunos deberás guardar tus códigos manualmente en algún otro medio o plataforma.

- [USACO IDE](https://ide.usaco.guide/) es un IDE de colaboración en tiempo real creado por el USA Computing Olympiad (USACO). **Recomendado por el Club**
- [Omega Up](https://omegaup.com/grader/ephemeral/) es un IDE creado por el Omega Up.
- [onlinegdb](https://www.onlinegdb.com/online_c++_compiler) este es el compilador en línea recomendado por el club, debido a que permite guardar los códigos al iniciar sesión junto con la compatibilidad completa con nuestra [plantilla de C++](https://cpc-gallos.github.io/blog/Plantilla/) 
- [tio.run](https://tio.run/#cpp-gcc) Compilador con soporte para múltiples versiones de librerías y estándares de C++ y debug y asi.
- [Programiz](https://www.programiz.com/cpp-programming/online-compiler/) es un compilador en línea para acompañar sus cursos de programación
- [cpp.sh](https://cpp.sh/) la ventaja de este editor es poder comparar las diferencias entre distintos estándares de C++ y distintos niveles de optimización del compilador, lo único malo es que no permite directivas `#pragma` ni la librería `<bits/stdc++.h>`
- [pythontutor](https://pythontutor.com/cpp.html#mode=edit) este es un muy buen debuger en línea ya que contiene representaciones gráficas para visualizar nuestros códigos y también permite el uso de la librería `<bits/stdc++.h>`, lo malo es que no tiene entrada de usuario (no permite `std::cin`), junto con otras [cosas incompatibles](https://docs.google.com/document/d/13_Bc-l2FKMgwPx4dZb0sv7eMfYMHhRVgBRShha8kgbU/edit)
- [OnlineCompiler.io](https://onlinecompiler.io/es/compilador-cpp-online) compilador en línea gratuito de C++ (G++ 15), sin registro y con un cuadro para la entrada estándar.

## <i class="fa-solid fa-cloud"></i> IDEs en la nube (Cloud)

- [Replit](https://replit.com/languages/cpp) es una plataforma para colaborar en tiempo real con código, la desventaja es que el plan gratuito solo te permite tener 3 proyectos públicos
- [Google Colab](https://colab.research.google.com/) es un servicio totalmente gratuito por parte de Google para usar [Jupyter Notebooks](https://docs.jupyter.org/en/latest/#what-is-a-notebook), para ejecutar C++ tendremos que usar el comando `%%writefile` para escribir hacia archivos, como lo sería el archivo `in.txt` donde pondremos todas las entradas del programa (necesario para la función `freopen`) y el archivo `.cpp` el cual compilaremos con el comando `!g++` y ejecutaremos de esta manera `!./a.out` 

![Google Colab ejemplo](/assets/img/posts/Entorno_Desarrollo/Google_Colab.png){: w="400" h="200"}

- [Github codespaces](https://github.com/features/codespaces) es VScode dentro de un servidor de Linux en la nube, compatible con todas las extensiones que desees.
    - GitHub Free 15 GB de espacio al mes con 120 horas
    - GitHub Pro  20 GB de espacio al mes con 180 horas

> Recuerda que tienes acceso de forma gratuita a [GitHub Pro](https://education.github.com/discount_requests/application) por ser estudiante
{: .prompt-tip }

- [cs50.dev](https://cs50.dev/) es GitHub codespaces gratuito y sin limite de tiempo, hosteado por la universidad de Harvard para el acompañamiento de sus [cursos](https://cpc-gallos.github.io/blog/Filtrar_Certificados/?issuer=harvard), este es el editor en la nube **recomendado por el club**. 

![cs50.dev ejemplo](/assets/img/posts/Entorno_Desarrollo/cs50dev.png){: w="600" h="300"}

> [cs50.dev](https://cs50.dev/) también es de mucha utilidad para correr otros IDEs en la nube como lo es el caso de Rstudio para R
{: .prompt-info }

## VScode IDE 

No confundir con [Visual Studio (el moradito)](https://visualstudio.microsoft.com/). VScode (el azulito) es el editor recomendado por el Club (quizas solamente [quitando lo de github copilot y cosas de IA](https://code.visualstudio.com/docs/agents/agent-troubleshooting/faq#_how-can-i-remove-copilot-from-vs-code)), esto debido principalmente por su amplio catalogo de extensiones.

> **Nota:** A VS Code le falta el compilador de C++ integrado, por lo que es necesario instalar el compilador por separado y vincularlo al editor de código. Consulta cómo [instalar el compilador en Windows](https://cpc-gallos.github.io/blog/Entorno_Desarrollo/#instalar-el-compilador-en--windows) o [instalar el compilador en macOS](https://cpc-gallos.github.io/blog/Entorno_Desarrollo/#instalar-el-compilador-en--macos) (Para los que usan **linux** no se preocupen usualmente ya viene con el compilador preinstalado en su sistema). 
{: .prompt-warning }

Para instalarlo podemos hacerlo desde su [página web](https://code.visualstudio.com/) o usando el gestor de paquetes 

- En <i class="fa-brands fa-microsoft"></i> Windows en ![powershell logo](https://nattia.com/wp-content/uploads/2024/04/Servicios-de-PowerShell.png){: w="15" h="15" } Powershell con el comando: 
```powershell
winget update; winget install -e --id  Microsoft.VisualStudioCode --override '/SILENT /mergetasks="!runcode,addcontextmenufiles,addcontextmenufolders"'
``` 

> Recuerda que en **Windows**, las carpetas de **Escritorio**,**Descargas** y **Documentos** suelen estar bajo `C:\Users\%USERNAME%\One Drive\`{: .filepath}
{: .prompt-warning }

- En <i class="fa-brands fa-apple"></i> MacOs con el gestor de paquetes ![homebrew logo](https://brew.sh/assets/img/homebrew.svg){: w="10" h="10" } [homebrew](https://brew.sh/):
```zsh
brew install --cask visual-studio-code
``` 
- En <i class="fa-brands fa-android"></i> Android con la terminal <i class="fa-solid fa-terminal"></i> [termux](https://termux.dev/en/) hay dos opciones:
    1.  Usar vscode-server (aplicación en línea similar a <https://vscode.dev/>, la cual tiene extensiones limitadas) que será accesible en cualquier navegador del dispositivo en las urls [localhost:8080](https://localhost:8080) o [127.0.0.1:8080](https://127.0.0.1:8080), se instala con los comandos:
    ```bash
    pkg update && pkg install tur-repo code-server
    code-server # este es el comando para ejecutar el servidor de vscode
    ```
    2. con los [escritorios nativos](https://cpc-gallos.github.io/blog/Entorno_Desarrollo/#-escritorios-nativos) con los comandos:
    ```bash
    pkg update && pkg install tur-repo code-oss
    ```
- En <i class="fa-brands fa-apple"></i> iOS/iPadOS no se puede a menos que se use un [escritorio emulado](https://cpc-gallos.github.io/blog/Entorno_Desarrollo/#-escritorio-emulado)

### Extensiones para VScode

- ![C/C++ logo](https://ms-vscode.gallerycdn.vsassets.io/extensions/ms-vscode/cpptools/1.21.2/1721683708278/Microsoft.VisualStudio.Services.Icons.Default){: w="15" h="15" } [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) esta es la extensión necesaria para poder correr código de C++ dentro de VScode
- ![Error lens logo](https://usernamehw.gallerycdn.vsassets.io/extensions/usernamehw/errorlens/3.20.0/1719044874383/Microsoft.VisualStudio.Services.Icons.Default){: w="15" h="15" }[Error lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) esta extensión nos muestra los errores que va dando el IDE o el compilador.
- ![CPH logo](https://divyanshuagrawal.gallerycdn.vsassets.io/extensions/divyanshuagrawal/competitive-programming-helper/2024.7.1721655847/1721655861341/Microsoft.VisualStudio.Services.Icons.Default){: w="15" h="15" }[Competitive Programming Helper](https://marketplace.visualstudio.com/items?itemName=DivyanshuAgrawal.competitive-programming-helper) esta es la extensión para poder probar los códigos antes de publicar y también podremos subir directamente los códigos a Codeforces de una manera muy rápida.

> **Tip:** Recuerda configurar VS Code para ejecutar casos de prueba locales y enviar soluciones directamente a Codeforces siguiendo la sección [Integrar Codeforces con VS Code](https://cpc-gallos.github.io/blog/Entorno_Desarrollo/#integrar-codeforces-con-vscode).
{: .prompt-tip }

#### Temas recomendados para VScode: 

- ![Material Icon logo](https://pkief.gallerycdn.vsassets.io/extensions/pkief/material-icon-theme/5.7.0/1721659637204/Microsoft.VisualStudio.Services.Icons.Default){: w="15" h="15" } [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme), ![nord logo](https://arcticicestudio.gallerycdn.vsassets.io/extensions/arcticicestudio/nord-visual-studio-code/0.19.0/1632602657822/Microsoft.VisualStudio.Services.Icons.Default){: w="15" h="15" }[nord](https://marketplace.visualstudio.com/items?itemName=arcticicestudio.nord-visual-studio-code), ![catpuccin logo](https://catppuccin.gallerycdn.vsassets.io/extensions/catppuccin/catppuccin-vsc/3.15.0/1721283061832/Microsoft.VisualStudio.Services.Icons.Default){: w="15" h="15" } [catppuccin](https://marketplace.visualstudio.com/items?itemName=Catppuccin.catppuccin-vsc), ![Gruvbox logo](https://jdinhlife.gallerycdn.vsassets.io/extensions/jdinhlife/gruvbox/1.19.0/1715219748445/Microsoft.VisualStudio.Services.Icons.Default){: w="15" h="15" } [GruvBox](https://marketplace.visualstudio.com/items?itemName=jdinhlife.gruvbox), ![Monokai logo](https://monokai.gallerycdn.vsassets.io/extensions/monokai/theme-monokai-pro-vscode/1.3.2/1713687166653/Microsoft.VisualStudio.Services.Icons.Default){: w="15" h="15" } [Monokai Pro](https://marketplace.visualstudio.com/items?itemName=monokai.theme-monokai-pro-vscode) o ![dracula logo](https://dracula-theme.gallerycdn.vsassets.io/extensions/dracula-theme/theme-dracula/2.25.1/1721220788613/Microsoft.VisualStudio.Services.Icons.Default){: w="15" h="15" } [dracula](https://marketplace.visualstudio.com/items?itemName=dracula-theme.theme-dracula) 


### Integrar Codeforces con VScode  

- Primero en  VScode tenemos que tener la extensión [Competitive Programming Helper (CPH)](https://marketplace.visualstudio.com/items?itemName=DivyanshuAgrawal.competitive-programming-helper), la nueva extensión del club de la universidad de Purdue [Competitive Programmers Union (CPU)](https://marketplace.visualstudio.com/items?itemName=thomasqm.cpu), tambien el [ICIE (with g++ in Linux)](https://marketplace.visualstudio.com/items?itemName=mikaelmello.icie), o tambien [CPH NG](https://marketplace.visualstudio.com/items?itemName=langningchen.cph-ng) 
- Tambien recomendamos alguna de estas extensiones para facilitar el analisis de BigO [LiveComplexity: Real-time Big-O Analysis](https://marketplace.visualstudio.com/items?itemName=livecomplexity.livecomplexity) o [BigO-me - Code Complexity Analyzer](https://marketplace.visualstudio.com/items?itemName=BigO-me.code-complexity-analyzer)
- Después cambiaremos el lenguaje por defecto a C++ y agregaremos la ruta (ubicación) de la [plantilla del club](https://cpc-gallos.github.io/blog/Plantilla/) a la configuración de la extensión Competitive Programming Helper (CPH) en VScode

![cph setting imagen](/assets/img/posts/Entorno_Desarrollo/cph_settings.png){: w="400" h="200"}

- Para <i class="fa-brands fa-firefox-browser"></i> firefox: Agrega las extensiones: [competitive companion](https://addons.mozilla.org/en-US/firefox/addon/competitive-companion/?utm_source=addons.mozilla.org&utm_medium=referral&utm_content=search) y [CPH Submit](https://addons.mozilla.org/en-US/firefox/addon/cph-submit/)

- Para navegadores basados en <i class="fa-brands fa-chrome"></i> chromium (<i class="fa-brands fa-chrome"></i> Google Chrome, <i class="fa-brands fa-edge"></i> Microsft Edge, <i class="fa-brands fa-opera"></i> Opera, <i class="fa-brands fa-brave"></i> Brave, etc.): Agrega las extensiones: [competitive companion](https://chromewebstore.google.com/detail/competitive-companion/cjnmckjndlpiamhfimnnjmnckgghkjbl) y [CPH Submit](https://chromewebstore.google.com/detail/cph-submit/ekplnobooikgpdbobcciehbhcmlklgnc) 

> CPH Submit puede no funcionar del todo bien en navegadores basados en Chromium, por lo que pueden intentar descargar una [versión más antigua](https://github.com/ArielParra/cph-submit-chromium) o usar Firefox.
{: .prompt-tip }

Para usarlas, ten tu sesión de Codeforces activa y también ten abierto VScode, cuando abras un problema en Codeforces haz clic en la extensión de competitive companion (el círculo verde con una cruz), después cámbiate a VScode donde verás unas opciones donde elegirás cpp, y listo podrás probar y publicar tu código desde VS Code. 

## Instalar el compilador en <i class="fa-brands fa-microsoft"></i> Windows 

- Primero tenemos que descargar el gestor de paquetes `msys2` desde su página oficial [www.msys2.org/](https://github.com/msys2/msys2-installer/releases/download/2024-05-07/msys2-x86_64-20240507.exe) o desde el gestor de paquetes integrado en Windows `winget` a través de una terminal (Powershell ![powershell logo](https://nattia.com/wp-content/uploads/2024/04/Servicios-de-PowerShell.png){: w="15" h="15" }), con el comando: 

```powershell
winget update ; winget install -e --id MSYS2.MSYS2
```

- Ya instalado, abrimos la terminal de **MSYS2 UCRT64** ![msys2 ucrt64 logo](https://www.msys2.org/docs/ucrt64.png){: w="15" h="15" }, copiamos (y pegamos con `SHIFT + INSERT`) y ejecutamos el siguiente comando (acepta presionando `Enter` 2 veces):

```powershell
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
``` 

> La descarga puede fallar o trabarse en algunas redes institucionales. Si la terminal parece congelada o se traba, presiona `Enter` (Windows a veces pausa la consola si se hace clic dentro), o cancela con `Ctrl + C` y vuelve a ejecutar el comando para reanudar la descarga donde se quedó.
{: .prompt-info }


![msys2 toolchain](https://raw.githubusercontent.com/CPC-GALLOS/Presentations/main/2024/img/1_001-toolchain.png){: w="500" h="300" }

- Ya terminada la instalación del compilador, procederemos a agregar el compilador al `path`. Para ello, buscamos alguna de estas palabras clave: "variables", **"path"**, "variables del sistema" en el buscador de Windows <i class="fa fa-magnifying-glass"></i> y abriremos la aplicación con icono de una computadora con una palomita ![computadora con una palomita](https://raw.githubusercontent.com/CPC-GALLOS/Presentations/main/2024/img/1_001_icono_path.png){: w="15" h="15" }, allí abriremos las variables y editaremos el path agregando la dirección: `C:\msys64\ucrt64\bin`. (en la segunda ventana recuerda seleccionar la línea que dice **"Path"** antes de hacer clic en "Edit")

```pwsh
C:\msys64\ucrt64\bin
```

![path de windows](https://raw.githubusercontent.com/CPC-GALLOS/Presentations/main/2024/img/1_001_path.png){: w="500" h="300" }


### Instalar el compilador en VScode de Windows (Opción 1)

- Instalar la [extensión C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) en VScode.

![Extensión de C++](/assets/img/posts/Entorno_Desarrollo/extencion_cpp.png)

- Después presionaremos `f1` para abrir el "command palette" y escribe **"walk"**,   

![Command Palette](/assets/img/posts/Entorno_Desarrollo/command_palette.png)

- Entonces al darle `enter` a la opción **"Welcome: Open Walkthrough..."**, nos aparecerán varias opciones de las cuales elegiremos la opción que mencione C/C++

![Get Started cpp](/assets/img/posts/Entorno_Desarrollo/Get_Started_cpp.png)

- Al darle `enter` a esa opción nos aparecerá esta pantalla donde en la sección que dice **"Setup your C++ Environment"** deberemos darle clic al botón azul que dice **"Select My Default Compiler"**, esto desplegará un menú en el Command Palette donde de nuevo deberemos elegir la opción que dice **"use g++.exe"**

![Setup C++](/assets/img/posts/Entorno_Desarrollo/select_compiler.png)

- Esto causará que se abra el explorador de archivos de Windows donde deberemos navegar hacia la ruta `C:/msys64/ucrt64/bin` y elegir el programa `g++.exe`

![Explorador de archivos](/assets/img/posts/Entorno_Desarrollo/file_explorer.png)

- Y listo. Con esto ya podremos compilar y ejecutar el código dentro de VScode dándole clic al símbolo de reproducir <i class="fa fa-play"></i>  en la parte superior derecha del editor, si hubiera algún problema intentar instalar el compilador con el [segundo método](https://cpc-gallos.github.io/blog/Entorno_Desarrollo/#instalar-el-compilador-en-vscode-de-windows-opción-2) aquí abajo.


### Instalar el compilador en VScode de Windows (Opción 2) 

- Ya instalada la [extensión C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) en VScode iremos hacia las configuraciones de la extensión.

![configuración de la extensión C/C++](https://raw.githubusercontent.com/CPC-GALLOS/Presentations/main/2024/img/1_001_cpp_settings.png){: w="500" h="300" }

- Ahí buscamos la opción que diga "compiler path", la cual nos manda al archivo [`settings.json`](https://code.visualstudio.com/docs/getstarted/settings#_settingsjson):
        
![imagen de settings.json](https://raw.githubusercontent.com/CPC-GALLOS/Presentations/main/2024/img/1_001_cpp_settings_json.png){: w="500" h="300" }

- Agregaremos estas líneas a los corchetes internos, teniendo cuidado de no borrar otras configuraciones si existieran (quitar los `{}` si es que existen o se quedaran sueltas). 
    ```json
    {
      "C_Cpp.default.compilerPath": "C:/msys64/ucrt64/bin",
      "C_Cpp.clang_format_path": "C:/msys64/ucrt64/bin"
    }
    ```
- Con esto ya podremos compilar y ejecutar el código dentro de VScode dándole click al símbolo de reproducir <i class="fa fa-play"></i>  en la parte superior derecha del editor

> **Ultima opción para solucionar cualquier error**: A veces al abrir una carpeta o proyecto, el compilador no detectará la librería de `<bits/stdc++.h>`, para solucionar esto, presionaremos `f1` para abrir el "command palette" y dentro de "C/C++: Edit Configurations (UI)" pondremos de nuevo el "Compiler Path", pero ahora incluyendo el compilador g++: `C:/msys64/ucrt64/bin/g++.exe`
{: .prompt-tip }
![C/C++ Config UI](/assets/img/posts/Entorno_Desarrollo/C_Config_UI.png)

## Instalar el compilador en <i class="fa-brands fa-apple"></i> MacOS

> Las Macs con chips M1, M2 o M3 usan la arquitectura ARM. Si ves el error `Bad CPU type in executable (os error 86)`, instala Rosetta con:
> ```bash
> softwareupdate --install-rosetta
> ```
{: .prompt-info }

### Con GNU gcc/g++

#### Opción 1 - Para MacOS >= 13 (Ventura), con Homebrew 

> [Video sin editar de los pasos a seguir](https://drive.google.com/file/d/1YwOvbWDNxFexcKIrqpuZVMbcLrZKQPYf/view?usp=sharing)
{: .prompt-info }

1. Primero, si no lo tenemos ya instalado, procedemos a instalar el gestor de paquetes de la comunidad para MacOs ![homebrew logo](https://brew.sh/assets/img/homebrew.svg){: w="10" h="10" } [homebrew](https://brew.sh/) abriendo una terminal y ejecutando el comando, para después dar varios enters:
    ```zsh
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```
1. después actualizamos los repositorios e instalamos el compilador gcc (el cual incluye g++ y la libreria `<bits/stdc++.h>`)
    ```zsh
    brew analytics off # opcional, desactiva la telemetría
    brew update
    brew install gcc --force-bottle
    ```
    > si sale el mensaje `Error: --force-bottle passed but gcc has no bottle` sigue la opción 2 con [Macports](https://cpc-gallos.github.io/blog/Entorno_Desarrollo/#opción-2---para-macos--13-monterey-y-anteriores-con-macports) 
    {: .prompt-warning}

1. luego quitamos el compilador g++ ligado a clang, para poder agregar el g++ ligado a GNU
    ```zsh
    sudo rm /usr/local/bin/g++
    sudo ln -s $(ls /usr/local/bin/g++-*) /usr/local/bin/g++
    ```
1. Al final tenemos que recargar la terminal y/o Vscode, para ver reflejados los cambios

#### Opción 2 - Para MacOS < 13 (Monterey y anteriores), con MacPorts

> [Video sin editar de los pasos a seguir](https://drive.google.com/file/d/1fGpOjI09CBFQ-xxtkUhfZU2aq9kyYEAW/view?usp=sharing)
{: .prompt-info }

1. Primero, si no lo tenemos ya instalado, procedemos a instalar Herramientas para desarrolladores de Apple ejecutando el siguiente comando en una terminal:  
    ```zsh
    xcode-select --install
    ```
1. ahora instalamos el gestor de paquetes ![Macports logo](https://avatars.githubusercontent.com/u/4225322?s=280&v=4){: w="20" h="20" }
 [MacPorts](https://www.macports.org/install.php) descargando el `.dmg` y siguiendo las indicaciones.
1. después actualizamos los repositorios e instalamos el compilador gcc (el cual incluye g++ y la libreria `<bits/stdc++.h>`)
    ```zsh
    sudo port selfupdate
    sudo port install gcc14
    ```
1. luego quitamos el compilador g++ ligado a clang, para poder agregar el g++ ligado a GNU
    ```zsh
    sudo rm /usr/local/bin/g++
    sudo ln -s $(ls /opt/local/bin/g++-*) /usr/local/bin/g++
    ```
1. Al final tenemos que recargar la terminal y/o Vscode, para ver reflejados los cambios


### con Clang (Xcode)

- Este es el compilador por defecto en ![Xcode logo](https://developer.apple.com/assets/elements/icons/xcode-12/xcode-12-96x96_2x.png){: w="15" h="15" } [Xcode](https://developer.apple.com/xcode/) y para instalar [Clang (LLVM)](https://clang.llvm.org/) ejecutaremos este comando en la ![MacOS terminal logo](https://help.apple.com/assets/63FFD63D71728623E706DB4F/63FFD63E71728623E706DB56/es_419/d94aa1c4979b25e9ffbda97fcbae219a.png){: w="15" h="15" } terminal:
    ```zsh
    xcode-select --install
    ```

- Clang no incluye la librería `<bits/stdc++>`, necesaria para usar la [plantilla del club](https://cpc-gallos.github.io/blog/Plantilla/), por lo que tendremos que instalarla manualmente con los siguientes comandos:
    ```zsh
    sudo mkdir -p /usr/local/include/bits
    sudo touch /usr/local/include/bits/stdc++.h
    echo '#define _GLIBCXX_HOSTED 1' | sudo tee /usr/local/include/bits/stdc++.h > /dev/null
    curl -sS https://raw.githubusercontent.com/gcc-mirror/gcc/master/libstdc%2B%2B-v3/include/precompiled/stdc%2B%2B.h | sudo tee -a /usr/local/include/bits/stdc++.h > /dev/null
    ```

> Recuerda **comentar** o **eliminar** las líneas `#pragma GCC optimize("Ofast,unroll-loops")` y `#pragma GCC target("avx2")` de la [plantilla de C++](https://cpc-gallos.github.io/blog/Plantilla/), debido a qué estas no son compatibles con Clang y darán un error de compilación!
{: .prompt-danger }


## Entorno de desarrollo en móviles <i class="fa-brands fa-android"></i> <i class="fa-brands fa-apple"></i> 

> En ambos casos recomendamos más el uso de [IDEs en la nube](https://cpc-gallos.github.io/blog/Entorno_Desarrollo/#-ides-en-la-nube-cloud) en especial el de la página <https://cs50.dev/> el cual a través de un navegador como Safari, Firefox o Chromium puedes agregar un acceso directo a tus aplicaciones.    
{: .prompt-tip }

![cs50.dev ejemplo](/assets/img/posts/Entorno_Desarrollo/cs50dev.png){: w="600" h="300"}

## Entorno de desarrollo en <i class="fa-brands fa-android"></i> Android

> Para un mejor desempeño al programar, recomiendo utilizar un teclado y/o mouse externo, ya sean por Bluetooth o por USB con un adaptador OTG o con un adaptador a USB C.
{: .prompt-tip }

### <i class="fa-solid fa-terminal"></i>terminal nativa + <i class="fa-solid fa-laptop-code"></i> editor de código
> En Android 12 y posteriores, suele haber el error ["Process completed (signal 9)"](https://github.com/termux/termux-app/issues/2366#issuecomment-1237468220) dentro de <i class="fa-solid fa-terminal"></i> termux. Para solucionarlo, favor de ir a este [blog por Andronix](https://docs.andronix.app/android-12/andronix-on-android-12-and-beyond#solutions)
{: .prompt-warning }


Termux es la terminal nativa de Android, está disponible en la Play Store, pero suele estar desactualizada por lo que recomiendo descargarla [directamente en GitHub](https://github.com/termux/termux-app) o a través de la tienda open-source [F-Droid](https://f-droid.org/en/packages/com.termux/)

Dentro de la terminal para poder instalar el compilador ejecutamos los siguientes comandos:
```bash
pkg update && pkg upgrade
pkg install build-essential
``` 
Para compilar un archivo de C++, primero navegamos a la carpeta donde este el archivo, recomiendo guardarlos en la carpeta de descargas del dispositivo (downloads), después compilamos el archivo con la extensión `.cpp` y para ejecutar el archivo resultante lo hacemos con `./a.out`:
```bash
cd ~/storage/downloads/
g++ archivo.cpp
./a.out
```

Para los editores de código el club recomienda cualquiera de estas tres opciones: 

1. ![Squircle CE logo](https://f-droid.org/repo/com.blacksquircle.ui/en-US/icon_FtV5qpmuJJ3IqYz5WwTDUqsxFK3kUeIONL3_hbDFlLg=.png){: w="15" h="15" } Squircle CE: disponible en la ![PlayStore logo](https://cdn-icons-png.flaticon.com/512/732/732208.png){: w="15" h="15" } [PlayStore](https://play.google.com/store/apps/details?id=com.blacksquircle.ui) o en ![fdroid logo](https://upload.wikimedia.org/wikipedia/commons/3/3c/F-Droid_Logo_4.svg){: w="15" h="15" } [fdroid](https://f-droid.org/es/packages/com.blacksquircle.ui/)
1. ![Acode logo](https://f-droid.org/repo/com.foxdebug.acode/en-US/icon_ljuxslVt96jUyr6FANAPcSTfaLbw4C61GnouGefIK-Y=.png){: w="15" h="15" } Acode: disponible en la ![PlayStore logo](https://cdn-icons-png.flaticon.com/512/732/732208.png){: w="15" h="15" } [PlayStore](https://play.google.com/store/apps/details?id=com.foxdebug.acodefree&hl=es_MX) o en ![fdroid logo](https://upload.wikimedia.org/wikipedia/commons/3/3c/F-Droid_Logo_4.svg){: w="15" h="15" } [fdroid](https://f-droid.org/es/packages/com.foxdebug.acode/)
1. ![TermuC logo](https://f-droid.org/repo/cn.rbc.termuc/en-US/icon_WE_yAkj-9_v41rmYZUVU4WiZ8Zz_C-pasNnJGwBmOG0=.png){: w="15" h="15" } TermuC: disponible en ![fdroid logo](https://upload.wikimedia.org/wikipedia/commons/3/3c/F-Droid_Logo_4.svg){: w="15" h="15" } [fdroid](https://f-droid.org/packages/cn.rbc.termuc/)

También recomiendo usar el explorador de archivos por defecto en Android "files" ya que este te permite acceder fácilmente a los archivos dentro de <i class="fa-solid fa-terminal"></i> termux, si no se tiene esta aplicación instalada se puede instalar esta versión similar: [files por marcapps](https://play.google.com/store/apps/details?id=com.marc.files&ref=apkcombo.com)

### <i class="fa-solid fa-desktop"></i> escritorios nativos

Estos métodos son recomendados para dispositivos de gama alta o recientes y para usuarios más avanzados, donde para [code-oss (VScode del tur-repo en termux)](https://cpc-gallos.github.io/blog/Entorno_Desarrollo/#vscode-ide) tendrás que instalar [extensiones manualmente](https://code.visualstudio.com/docs/editor/extension-marketplace#_install-from-a-vsix).

- [farmerbb taskbar](https://github.com/farmerbb/Taskbar) similar a [samsung dex](https://www.samsung.com/es/apps/samsung-dex/) donde permite tener ventanas flotantes
    ![taskbar Desktop](https://play-lh.googleusercontent.com/wGPml0clBKL27Ee0kL0rz3frMQtnUfh_uePsyO2f3-OAzp7dK_JX5DYUJYkKEXgIPl8=w5120-h2880)
- [Smart Dock](https://github.com/axel358/smartdock) es un escritorio similar al que tiene chromeOS.
    ![Smart Dock Desktop](https://github.com/axel358/smartdock/raw/main/fastlane/metadata/android/en-US/images/phoneScreenshots/1.png)
- [DroidMaster](https://github.com/LinuxDroidMaster/Termux-Desktops/blob/main/Documentation/native/termux_native.md) usa escritorios de linux como xfce4, se ocupa instalar [termux-x11](https://github.com/termux/termux-x11) y seguir la guía de instalación desde su GitHub
    ![DroidMaster Desktop](https://raw.githubusercontent.com/LinuxDroidMaster/Termux-Desktops/main/Documentation/images/preview_native.jpg)


## Entorno de desarrollo en <i class="fa-brands fa-apple"></i> iOS/iPadOS

> Para un mejor desempeño al programar, recomiendo utilizar un teclado y/o mouse externo, ya sean por Bluetooth o por USB con un adaptador/dongle Lightning o con un adaptador/dongle a USB C.
{: .prompt-tip }

### <i class="fa-solid fa-terminal"></i>terminal emulada + <i class="fa-solid fa-laptop-code"></i> editor de código

iOS no tiene una terminal nativa sin jailbreak, por lo qué la mejor opción es usar terminales como:

#### a-Shell (Clang)

- ![a-Shell logo](https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/30/1d/6b/301d6b52-6d27-6897-5acc-e8b01e1152f4/Placeholder.mill/400x400bb-75.webp){: w="15" h="15" } [a-Shell](https://apps.apple.com/es/app/a-shell/id1473805438): es la opción **más recomendada** para iOS y iPadOS, ya que ofrece un contacto mucho más directo y fluido con las carpetas del sistema de iOS (a través de la app ![Files logo](https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/42/fb/9f/42fb9f8e-768b-4b7a-155b-660ed2d52fd0/Placeholder.mill/400x400bb-75.webp){: w="15" h="15" } [Archivos](https://apps.apple.com/mx/app/archivos/id1232058109)). Como compila a WebAssembly en vez de emular una CPU x86 completa, su rendimiento y velocidad de compilación son notablemente superiores a iSH.

Para instalar el compilador Clang en a-Shell, ejecutamos el siguiente comando:
```bash
pkg install llvm-22
```

> Asegúrate de usar la versión completa de [a-Shell](https://apps.apple.com/es/app/a-shell/id1473805438) y no *a-Shell mini*.
{: .prompt-info }

Como usa **Clang**, los pasos para configurarlo son similares a [macOS con Xcode](https://cpc-gallos.github.io/blog/Entorno_Desarrollo/#con-clang-xcode). Clang no incluye la librería `<bits/stdc++.h>` (necesaria para la [plantilla del club](https://cpc-gallos.github.io/blog/Plantilla/)), por lo que debemos descargarla y configurar los alias del compilador ejecutando los siguientes comandos dentro de a-Shell:

```bash
mkdir -p ~/Library/usr/include/c++/v1/bits
echo '#define _GLIBCXX_HOSTED 1' | tee ~/Library/usr/include/c++/v1/bits/stdc++.h > /dev/null
echo '#define _WASI_EMULATED_SIGNAL 1' | tee -a ~/Library/usr/include/c++/v1/bits/stdc++.h > /dev/null
curl -sS https://raw.githubusercontent.com/gcc-mirror/gcc/master/libstdc%2B%2B-v3/include/precompiled/stdc%2B%2B.h | tee -a ~/Library/usr/include/c++/v1/bits/stdc++.h > /dev/null
echo 'alias clang="clang++ -fno-exceptions"' | tee ~/Documents/.profile > /dev/null
source ~/Documents/.profile
```

> Al igual que en macOS con Clang, recuerda **comentar** o **eliminar** las líneas `#pragma GCC optimize("Ofast,unroll-loops")` y `#pragma GCC target("avx2")` de la [plantilla de C++](https://cpc-gallos.github.io/blog/Plantilla/), debido a que no son compatibles con Clang y provocarán un error de compilación.
{: .prompt-danger }

Para compilar y ejecutar tus códigos en a-Shell:
1. Puedes guardar o editar tus archivos `.cpp` dentro de la carpeta `a-Shell` desde la app ![Files logo](https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/42/fb/9f/42fb9f8e-768b-4b7a-155b-660ed2d52fd0/Placeholder.mill/400x400bb-75.webp){: w="15" h="15" } [Archivos (Files)](https://apps.apple.com/mx/app/archivos/id1232058109) de iOS o con un editor de código.
2. Compilas y ejecutas en la terminal con:
```bash
clang main.cpp
./main
```

#### iSH (GCC)

- ![ish logo](https://ish.app/assets/icon.png){:  w="15" h="15" } [ish](https://ish.app) con la que podremos compilar nuestros códigos de forma local.

Para descargar el compilador, dentro de ish ejecutaremos los siguientes comandos:
```bash
apk update && apk upgrade
apk add build-base
```
para compilar código es tan fácil como agregar los archivos `.cpp` a la carpeta `root` desde el explorador de archivos de iOS ![Files logo](https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/42/fb/9f/42fb9f8e-768b-4b7a-155b-660ed2d52fd0/Placeholder.mill/400x400bb-75.webp){: w="15" h="15" .normal } [Archivos (Files)](https://apps.apple.com/mx/app/archivos/id1232058109) dentro de [la carpeta de iSH](https://github.com/ish-app/ish/wiki/View-iSH-files-in-Files-App) y ejecutarlos con `./a.out` 
```bash
g++ archivo.cpp
./a.out
```

Para los editores de código el club recomienda:
- ![koder logo](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSKbHWmAPHctAdBnQybNwYpIq9ikzDs11yC8g&s){:  w="15" h="15" } [koder](https://koderapp.com/)
- ![Textastic logo](https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/7c/72/99/7c72991b-2f5d-8468-687f-795fac171061/Textastic_App_Icon-0-0-1x_U007epad-0-1-0-sRGB-85-220.png/256x256bb.png){: w="15" h="15" } [Textastic](https://apps.apple.com/us/app/textastic-code-editor/id1049254261)

### <i class="fa-solid fa-desktop"></i> escritorio emulado

- Esto se hace a través de ![UTM logo](https://getutm.app/assets/img/appicon.png){: w="20" h="20" } [UTM SE](https://apps.apple.com/mx/app/utm-se-retro-pc-emulator/id1564628856) y es recomendado especialmente para iPads, ya que la aplicación corre algo lento debido a que es emulado, pero para un mejor rendimiento recomiendo usar [Debian 11 (LXDE)](https://naveenrajm7.github.io/utm-gallery/vms/debian11.html) y para instalar VScode recomiendo seguir [esta guía oficial](https://code.visualstudio.com/docs/setup/linux#_debian-and-ubuntu-based-distributions)

![Debian Desktop](/assets/img/posts/Entorno_Desarrollo/debian11.png)

> Se puede llegar a un mejor rendimiento usando un tipo de paravirtualización con SPICE y JIT con TCG, pero requiere un conocimiento más avanzado y seguir [más pasos](https://docs.getutm.app/installation/ios/).
{: .prompt-info }

## Referencias

- Coder. (s.f). *Termux*. Recuperado de <https://coder.com/docs/code-server/termux> 
- GitHub. (s.f.). *About billing for GitHub Codespaces*. Recuperado de <https://docs.github.com/en/billing/managing-billing-for-github-codespaces/about-billing-for-github-codespaces>
- Moin, S. (2019). *How to include bits/stdc++.h header file on macOS*. Recuperado de <https://codeforces.com/blog/entry/70957>
- Holzschuh, N. (s.f.). *a-Shell*. Recuperado de <https://github.com/holzschu/a-shell>
- Replit. (s.f). *Build, deploy, and scale at any stage of growth*. Recuperado de <https://replit.com/pricing>
- Visual Studio Code. (s.f.). *Installing MinGW to build C++ Code on Windows*. Recuperado de <https://www.youtube.com/watch?v=oC69vlWofJQ>
