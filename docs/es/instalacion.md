# Instalación y Configuración Inicial

Git funciona en Windows, Linux y macOS. En esta página vas a instalarlo y a decirle quién eres. Solo tendrás que hacerlo **una vez** en cada ordenador.

!!! info "¿Qué es una terminal?"
    Git se usa sobre todo escribiendo órdenes en una **terminal**: una ventana donde escribes texto en lugar de hacer clic. En Windows se llama **PowerShell** o **Git Bash**; en Linux y macOS, **Terminal**. Escribes la orden, pulsas ++enter++ y el ordenador la ejecuta. No te preocupes: solo tendrás que copiar los comandos de esta guía (cada bloque tiene un botón para copiarlo).

## Requisitos del sistema

No necesitas un ordenador potente. Esto es lo que te hace falta:

| Qué necesitas | Mínimo | Recomendado | ¿Obligatorio? |
| :--- | :---: | :---: | :---: |
| **Sistema operativo** | Windows 10 / Linux / macOS | Windows 11 o Ubuntu 24.04 | :material-check-circle: Sí |
| **Espacio libre en disco** | 150 MB | 500 MB | :material-check-circle: Sí |
| **Terminal** (ventana de comandos) | PowerShell | Git Bash (viene con Git) | :material-check-circle: Sí |
| **Editor de texto** | Bloc de notas | Visual Studio Code (gratis) | :material-check-circle: Sí |
| **Cuenta en GitHub** | No hace falta para empezar | Sí, para compartir tu trabajo | Opcional |

## Instalación

Elige la pestaña de tu sistema operativo:

=== ":material-microsoft-windows: Windows (winget)"

    La forma más rápida. Abre **PowerShell** (búscalo en el menú Inicio), pega esta orden y pulsa ++enter++:

    ```powershell
    winget install --id Git.Git -e --source winget
    ```

    Cuando termine, **cierra PowerShell y vuelve a abrirlo**. Si no lo haces, la ventana todavía no sabrá que Git está instalado.

=== ":material-microsoft-windows: Windows (instalador)"

    Si prefieres el método clásico de "siguiente, siguiente":

    1. Descarga el instalador desde [git-scm.com/download/win](https://git-scm.com/download/win).
    2. Abre el archivo descargado (se llama algo como `Git-2.47.1-64-bit.exe`) y sigue los pasos de la imagen.

    ![Pasos del asistente de instalación de Git en Windows](img/instalacion-windows.svg)

    !!! tip "¿Qué opciones elijo?"
        En casi todas las pantallas basta con pulsar **Next** (siguiente). Solo fíjate en dos: el **editor por defecto** (elige Visual Studio Code si lo tienes) y el **nombre de la rama inicial** (escribe `main`).

=== ":material-linux: Linux"

    Abre la Terminal y escribe la orden de tu distribución. `sudo` sirve para instalar como administrador, así que te pedirá tu contraseña:

    ```bash
    # Debian / Ubuntu
    sudo apt update
    sudo apt install git -y

    # Fedora / RHEL
    sudo dnf install git -y

    # Arch Linux
    sudo pacman -S git
    ```

=== ":material-apple: macOS"

    Abre la Terminal y usa una de estas dos opciones:

    ```bash
    # Opción 1: con Homebrew (si lo tienes instalado)
    brew install git

    # Opción 2: con las herramientas de Apple (se abrirá una ventana para instalarlas)
    xcode-select --install
    ```

## Verificar la instalación

Vamos a comprobar que Git se ha instalado bien. Abre una terminal y escribe:

```bash
git --version
```

Si todo ha ido bien, verás un mensaje con el número de versión, por ejemplo `git version 2.47.1.windows.1`. ¡Ya tienes Git!

!!! failure "Me sale el error «git» no se reconoce como un comando"
    Significa que la terminal no encuentra Git. Prueba esto:

    1. Cierra la terminal y vuelve a abrirla.
    2. Si sigue fallando, reinicia el ordenador.
    3. Si aun así no va, vuelve a instalar Git y, en la pantalla **"Adjusting your PATH"**, marca la opción **«Git from the command line and also from 3rd-party software»**.

## Configuración inicial

Antes de guardar tu primera versión, Git necesita saber **quién eres**. Tu nombre y tu correo aparecerán en cada cambio que guardes, igual que una firma. Solo se hace una vez: la palabra `--global` significa "para todos mis proyectos".

Copia estas órdenes, cambiando el nombre y el correo por los tuyos:

```bash
# Tu nombre y tu correo (obligatorio)
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"

# Que la rama principal se llame "main" (recomendado)
git config --global init.defaultBranch main

# Usar Visual Studio Code para escribir mensajes (opcional)
git config --global core.editor "code --wait"

# Ajuste de los saltos de línea: en Windows pon true; en Linux o macOS pon input
git config --global core.autocrlf true

# Ver cómo ha quedado todo
git config --global --list
```

Al final deberías ver algo parecido a esto:

![Configuración inicial de Git en la terminal](img/terminal-config.svg)

??? info "Para curiosos: los niveles de configuración"
    Git puede guardar la configuración en tres sitios distintos:

    | Opción | Para quién | Dónde se guarda |
    | :--- | :--- | :--- |
    | `--system` | Todos los usuarios del ordenador | `C:\Program Files\Git\etc\gitconfig` |
    | `--global` | Solo tu usuario (lo normal) | `~/.gitconfig` |
    | `--local` | Solo un proyecto concreto | `.git/config` dentro del proyecto |

    Si una opción está en varios sitios, gana la más concreta: `local` gana a `global`, y `global` gana a `system`.

## Conectar Git con GitHub mediante SSH

Este paso solo hace falta si vas a usar **GitHub**. Sirve para que GitHub te reconozca sin pedirte la contraseña cada vez.

Funciona con una **pareja de llaves**: una **pública**, que es como un candado que le das a GitHub, y una **privada**, que es la llave que abre ese candado y que se queda en tu ordenador.

1. Crea las llaves (cuando te pregunte algo, pulsa ++enter++ para aceptar lo que viene por defecto):

    ```bash
    ssh-keygen -t ed25519 -C "tu-correo@ejemplo.com"
    ```

2. Muestra la llave pública y cópiala entera:

    ```bash
    cat ~/.ssh/id_ed25519.pub
    ```

3. En la web de GitHub, entra en **Settings → SSH and GPG keys → New SSH key**, pega la llave y guarda.

4. Comprueba que funciona:

    ```bash
    ssh -T git@github.com
    # Hi usuario! You've successfully authenticated...
    ```

    Si ves un saludo con tu nombre de usuario, está todo listo.

!!! warning "Nunca compartas tu llave privada"
    El archivo `id_ed25519` (el que **no** termina en `.pub`) es tu llave privada: quien la tenga puede hacerse pasar por ti. A GitHub solo se le da el archivo que termina en `.pub`.

[Siguiente: Uso y Funcionamiento :material-arrow-right:](uso.md){ .md-button }
