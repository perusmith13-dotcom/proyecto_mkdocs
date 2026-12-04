# Installation and Initial Setup

Git works on Windows, Linux and macOS. On this page you'll install it and tell it who you are. You only need to do this **once** on each computer.

!!! info "What is a terminal?"
    Git is mostly used by typing commands in a **terminal**: a window where you type text instead of clicking. On Windows it's called **PowerShell** or **Git Bash**; on Linux and macOS, **Terminal**. You type the command, press ++enter++ and the computer runs it. Don't worry: you only need to copy the commands from this guide (each block has a button to copy it).

## System requirements

You don't need a powerful computer. This is what you need:

| What you need | Minimum | Recommended | Required? |
| :--- | :---: | :---: | :---: |
| **Operating system** | Windows 10 / Linux / macOS | Windows 11 or Ubuntu 24.04 | :material-check-circle: Yes |
| **Free disk space** | 150 MB | 500 MB | :material-check-circle: Yes |
| **Terminal** (command window) | PowerShell | Git Bash (comes with Git) | :material-check-circle: Yes |
| **Text editor** | Notepad | Visual Studio Code (free) | :material-check-circle: Yes |
| **GitHub account** | Not needed to get started | Yes, to share your work | Optional |

## Installation

Choose the tab for your operating system:

=== ":material-microsoft-windows: Windows (winget)"

    The fastest way. Open **PowerShell** (search for it in the Start menu), paste this command and press ++enter++:

    ```powershell
    winget install --id Git.Git -e --source winget
    ```

    When it finishes, **close PowerShell and open it again**. If you don't, the window won't know Git is installed yet.

=== ":material-microsoft-windows: Windows (installer)"

    If you prefer the classic "next, next" method:

    1. Download the installer from [git-scm.com/download/win](https://git-scm.com/download/win).
    2. Open the downloaded file (it's called something like `Git-2.47.1-64-bit.exe`) and follow the steps in the picture.

    ![Steps of the Git installation wizard on Windows](img/instalacion-windows.svg)

    !!! tip "Which options should I choose?"
        On almost every screen you can just press **Next**. Only pay attention to two: the **default editor** (choose Visual Studio Code if you have it) and the **initial branch name** (type `main`).

=== ":material-linux: Linux"

    Open the Terminal and type the command for your distribution. `sudo` is used to install as administrator, so it will ask for your password:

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

    Open the Terminal and use one of these two options:

    ```bash
    # Option 1: with Homebrew (if you have it installed)
    brew install git

    # Option 2: with Apple's tools (a window will open to install them)
    xcode-select --install
    ```

## Verify the installation

Let's check that Git was installed correctly. Open a terminal and type:

```bash
git --version
```

If everything went well, you'll see a message with the version number, for example `git version 2.47.1.windows.1`. You now have Git!

!!! failure "I get the error 'git' is not recognized as a command"
    It means the terminal can't find Git. Try this:

    1. Close the terminal and open it again.
    2. If it still fails, restart your computer.
    3. If it still doesn't work, reinstall Git and, on the **"Adjusting your PATH"** screen, select **"Git from the command line and also from 3rd-party software"**.

## Initial setup

Before saving your first version, Git needs to know **who you are**. Your name and email will appear on every change you save, like a signature. You only do this once: the word `--global` means "for all my projects".

Copy these commands, replacing the name and email with yours:

```bash
# Your name and email (required)
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"

# Call the main branch "main" (recommended)
git config --global init.defaultBranch main

# Use Visual Studio Code to write messages (optional)
git config --global core.editor "code --wait"

# Line endings setting: on Windows use true; on Linux or macOS use input
git config --global core.autocrlf true

# See how everything looks
git config --global --list
```

At the end you should see something like this:

![Initial Git configuration in the terminal](img/terminal-config.svg)

??? info "For the curious: configuration levels"
    Git can store its settings in three different places:

    | Option | For whom | Where it's stored |
    | :--- | :--- | :--- |
    | `--system` | All users on the computer | `C:\Program Files\Git\etc\gitconfig` |
    | `--global` | Only your user (the usual one) | `~/.gitconfig` |
    | `--local` | Only one specific project | `.git/config` inside the project |

    If a setting is in several places, the most specific one wins: `local` beats `global`, and `global` beats `system`.

## Connecting Git to GitHub with SSH

You only need this step if you're going to use **GitHub**. It lets GitHub recognise you without asking for your password every time.

It works with a **pair of keys**: a **public** one, which is like a padlock you give to GitHub, and a **private** one, which is the key that opens that padlock and stays on your computer.

1. Create the keys (when it asks you anything, press ++enter++ to accept the defaults):

    ```bash
    ssh-keygen -t ed25519 -C "your-email@example.com"
    ```

2. Show the public key and copy all of it:

    ```bash
    cat ~/.ssh/id_ed25519.pub
    ```

3. On the GitHub website, go to **Settings → SSH and GPG keys → New SSH key**, paste the key and save.

4. Check that it works:

    ```bash
    ssh -T git@github.com
    # Hi username! You've successfully authenticated...
    ```

    If you see a greeting with your username, you're all set.

!!! warning "Never share your private key"
    The `id_ed25519` file (the one that does **not** end in `.pub`) is your private key: whoever has it can pretend to be you. Only give GitHub the file that ends in `.pub`.

[Next: Usage and Operation :material-arrow-right:](uso.md){ .md-button }
