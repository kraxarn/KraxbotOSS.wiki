This guide will show you how to get KraxbotOSS running on most Linux distributions. In the future, there might be an executable you can use, but for now, you need to follow this.

## Installing Mono
To run the app, you need to install Mono. Enter this command depending on your Linux distribution:

| Distribution | Command |
| ------------ | ------- |
| Ubuntu / Mint / Debian | `sudo apt install mono-complete` |
| OpenSUSE / SLES | `sudo zypper in mono-complete` |
| Arch | `sudo pacman -S mono` |
| Fedora / CentOS | `sudo yum install mono` |
| macOS | `brew install mono` |

## Downloading Kraxbot
Just head over to the [Releases](https://github.com/KraXarN/KraxbotOSS/releases) page and download the latest version for Windows.

## Running it
Either open up a terminal in the current folder and run `mono KraxbotOSS.exe` or open `KraxbotOSS.exe` and when it asks what you want to open it with, select `mono`

# Troubleshooting
If you run into any issues, feel free to open an issue