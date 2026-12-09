# 🚀 Instalação: Fedora KDE Minimal

<br>

## 📑 Índice de Instalação e Configuração
- 🖥️ **Instalação**
  - [Baixar a ISO](#baixar-a-iso)
  - [Instalando KDE](#instalando-kde)
  - [Habilitando serviços](#habilitando-serviços)

- 🌐 **Navegadores**
  - [Instalar Firefox](#instalar-firefox)
  - [Instalar Google Chrome](#instalar-google-chrome)

- 📦 **Repositórios e Codecs**
  - [Habilitar RPM Fusion](#habilitar-rpm-fusion)
  - [Plugins de Áudio e Vídeo](#plugins-de-áudio-e-vídeo)

- 🎨 **Interface & Customização**
  - [Instalar Papirus Icons](#instalar-papirus-icons--folders)

- 💻 **Apps e Desenvolvimento**
  - [Flatpak](#instalar-flatpak)
  - [Gnome Boxes](#gnome-boxes)
  - [Visual Studio Code](#visual-studio-code)
  - [Node.js e Python](#nodejs-e-python)
  - [Fontes e Apps Essenciais](#fontes-e-apps-essenciais)

- 🐚 **Customização do Terminal (ZSH)**
  - [Instalação e Oh My Zsh](#instalação-e-oh-my-zsh)
  - [Plugins do ZSH](#plugins-do-zsh)

- 🧹 **Atualização e Limpeza**
  - [Script para atualização e limpeza do sistema (Sistema, Flatpak e Firmware)](#script-para-atualização-e-limpeza-do-sistema-sistema-flatpak-e-firmware)

<br>

---

## 🖥️ Instalação

### Baixar a ISO

Baixar a ISO [Fedora Everything](https://fedoraproject.org/misc/#everything)

### Instalando

Durante a instalação, selecionar `Fedora Custom Operating System` (instalação mínima).

Depois de instalado, ao cair no terminal, rodar os comandos abaixo:

#### Instalando KDE

```bash
sudo dnf install plasma-desktop plasma-workspace-wayland plasma-login-manager kscreen plasma-nm konsole dolphin pipewire-pulse xdg-desktop-portal-kde plasma-pa brightnessctl bluez bluedevil spectacle plasma-systemmonitor NetworkManager-wifi joystick kernel-modules-extra ark wireplumber kate hwinfo kinfocenter udisks2 plasma-disks mesa-va-drivers kde-gtk-config flatpak
```

Extras opcionais do ambiente KDE (papéis de parede, KDE Connect, Discover):

```bash
sudo dnf install plasma-workspace-wallpapers kde-connect emoji-picker plasma-browser-integration fastfetch plasma-discover plasma-discover-flatpak
```

#### Habilitando serviços

```bash
sudo systemctl enable plasmalogin
sudo systemctl set-default graphical.target
sudo systemctl enable NetworkManager
sudo systemctl enable bluetooth
```

Reiniciar o sistema:

```bash
sudo reboot
```

<br>

---

## 🌐 Navegadores

### Instalar Firefox

```bash
sudo dnf install firefox
```

### Instalar Google Chrome

```bash
sudo dnf install fedora-workstation-repositories
sudo dnf config-manager setopt google-chrome.enabled=1
sudo dnf install google-chrome-stable
```

<br>

---

## 📦 Repositórios e Codecs

### Habilitar RPM Fusion

```bash
sudo dnf install [https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm](https://download1.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm) -E %fedora).noarch.rpm [https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm](https://download1.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm) -E %fedora).noarch.rpm
```

### Plugins de Áudio e Vídeo

```bash
sudo dnf install gstreamer1-plugins-{bad-*,good-*,base} gstreamer1-plugin-openh264 gstreamer1-libav --exclude=gstreamer1-plugins-bad-free-devel
sudo dnf install lame* --exclude=lame-devel
sudo dnf install ffmpeg-libs libva-utils
```

*(Opcional para aceleração de vídeo AMD completa via RPM Fusion)*:

```bash
sudo dnf swap mesa-va-drivers mesa-va-drivers-freeworld
```

<br>

---

## 🎨 Interface & Customização

### Instalar Papirus Icons & Folders

```bash
sudo dnf install papirus-icon-theme
```

<br>

---

## 💻 Apps e Desenvolvimento

### Instalar Flatpak

```bash
sudo dnf install flatpak
flatpak remote-add --if-not-exists flathub [https://dl.flathub.org/repo/flathub.flatpakrepo](https://dl.flathub.org/repo/flathub.flatpakrepo)
```

*(Reinicie o sistema ou a sessão após adicionar o Flathub para atualizar os caminhos dos apps).*

### Gnome Boxes

```bash
flatpak install flathub org.gnome.Boxes
```

### Visual Studio Code

```bash
sudo rpm --import [https://packages.microsoft.com/keys/microsoft.asc](https://packages.microsoft.com/keys/microsoft.asc)
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=[https://packages.microsoft.com/yumrepos/vscode](https://packages.microsoft.com/yumrepos/vscode)\nenabled=1\ngpgcheck=1\ngpgkey=[https://packages.microsoft.com/keys/microsoft.asc](https://packages.microsoft.com/keys/microsoft.asc)" > /etc/yum.repos.d/vscode.repo'
sudo dnf install code -y
```

### Node.js e Python

```bash
sudo dnf install npm nodejs git curl python3-idle android-tools fastboot
```

### Fontes e Apps Essenciais

```bash
sudo dnf install fira-code-fonts ibm-plex-mono-fonts jetbrains-mono-fonts-all steam steam-devices ktorrent kweather
```

<br>

---

## 🐚 Customização do Terminal (ZSH)

### Instalação e Oh My Zsh

```bash
sudo dnf install zsh util-linux-user git
sh -c "$(curl -fsSL [https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh](https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh))"
```

### Plugins do ZSH

```bash
cd ~/.oh-my-zsh/custom/plugins
git clone [https://github.com/zsh-users/zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)
git clone [https://github.com/marlonrichert/zsh-autocomplete](https://github.com/marlonrichert/zsh-autocomplete)
git clone [https://github.com/zsh-users/zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting)
```

Editar o `.zshrc` (sem `sudo`, pois fica na sua pasta pessoal):

```bash
nano ~/.zshrc
```

Adicionar/ajustar:

```bash
plugins=(
    git
    zsh-autosuggestions
    zsh-autocomplete
    zsh-syntax-highlighting
)

# Priorizar histórico recente nas sugestões
ZSH_AUTOSUGGEST_STRATEGY=(match_prev_cmd history completion)

# Cor do autocomplete
ZSH_AUTOSUGGEST_HIGHLIGHT_STYLE="fg=6"
```

<br>

---

## 🧹 Atualização e Limpeza

### Script para atualização e limpeza do sistema (Sistema, Flatpak e Firmware)

```bash
#!/bin/bash

VERDE='\033[0;32m'
AZUL='\033[0;34m'
RESET='\033[0m'

echo -e "\n${AZUL}--- Iniciando Atualização Completa ---${RESET}\n"

# 1. Atualizar pacotes do sistema
if [ -f /etc/fedora-release ]; then
    echo -e "${VERDE}[1/4] Atualizando pacotes do sistema (DNF)...${RESET}"
    sudo dnf upgrade --refresh
elif [ -f /etc/os-release ] && grep -q "opensuse" /etc/os-release; then
    echo -e "${VERDE}[1/4] Atualizando pacotes do sistema (Zypper)...${RESET}"
    sudo zypper ref
    sudo zypper dup
elif grep -q "ID=linuxmint" /etc/os-release 2>/dev/null; then
    echo -e "${VERDE}[1/4] Atualizando pacotes do sistema (Apt)...${RESET}"
    sudo apt-get update
    sudo apt-get upgrade -y
    sudo apt-get dist-upgrade -y
else
    echo "Sistema não identificado."
fi

# 2. Atualizar Flatpaks
if command -v flatpak &> /dev/null; then
    echo -e "\n${VERDE}[2/4] Atualizando Flatpaks...${RESET}\n"
    flatpak update -y
    flatpak uninstall --unused -y
fi

# 3. Atualizar Firmware (LVFS)
if command -v fwupdmgr &> /dev/null; then
    echo -e "\n${VERDE}[3/4] Verificando atualizações de Firmware...${RESET}\n"
    fwupdmgr refresh --force
    fwupdmgr get-updates
    fwupdmgr update
fi

# 4. Limpeza de Cache e Logs
echo -e "\n${VERDE}[4/4] Iniciando limpeza...${RESET}\n"

if [ -f /etc/fedora-release ]; then
    sudo dnf clean all
elif [ -f /etc/os-release ] && grep -q "opensuse" /etc/os-release; then
    sudo zypper clean -a
elif grep -q "ID=linuxmint" /etc/os-release 2>/dev/null; then
    sudo apt-get autoremove -y
    sudo apt-get autoclean
fi

sudo journalctl --vacuum-time=2d
rm -rf ~/.cache/thumbnails/*

echo -e "\n${AZUL}--- Sistema Atualizado e Limpo! ---${RESET}\n"
command -v fastfetch &> /dev/null && fastfetch
```
