Essential steps and recommendations after successful Re-Arch installation.

## 🎉 Installation Complete! Now What?

### 🔄 First Boot (2-3 minutes)

After installation, your first boot will take slightly longer as the system:
- Initializes user accounts and permissions
- Configures desktop environment settings
- Sets up package management repositories
- Starts system services for the first time

**This is normal and only happens once.**

## ✅ Success Checklist - Verify Everything Works

Before proceeding with customization, verify your installation is working correctly:

### 1. **System Boot**
- [ ] System boots to login screen without errors
- [ ] Login screen displays correctly (SDDM/GDM/LightDM)
- [ ] No error messages during boot process

### 2. **Desktop Environment**
- [ ] Can log in with default credentials (`user`/`rearch`)
- [ ] Desktop environment loads completely
- [ ] System tray and taskbar are functional
- [ ] Window management works (minimize, maximize, close)

### 3. **Network Connectivity**
- [ ] Internet connection is working
- [ ] Can browse websites
- [ ] Package managers can connect (try `sudo pacman -Sy`)

### 4. **Audio System**
- [ ] Audio devices are detected
- [ ] Sound plays correctly
- [ ] Volume controls work

### 5. **Display and Graphics**
- [ ] Screen resolution is correct
- [ ] Multiple monitors work (if applicable)
- [ ] Graphics acceleration is functional

If any item fails, see the [Troubleshooting](Troubleshooting) page before proceeding.

## 🔧 Essential First Steps After Login

### 1. **Change Default Credentials** (CRITICAL)

**For security, change the default password immediately:**

```bash
# Change password for current user
passwd

# Optional: Change username (requires advanced knowledge)
# See "Advanced User Management" section below
```

### 2. **Install Web Browser** (REQUIRED)

**No browser is included by default.** Install via Flatpak:

```bash
# Firefox (recommended)
flatpak install flathub org.mozilla.firefox

# Chrome
flatpak install flathub com.google.Chrome

# Chromium
flatpak install flathub org.chromium.Chromium

# Brave
flatpak install flathub com.brave.Browser
```

### 3. **Install AUR Helper** (OPTIONAL)

If you plan to use AUR packages:

```bash
# Install dependencies
sudo pacman -S base-devel git

# Clone and build paru
git clone https://aur.archlinux.org/paru.git
cd paru
makepkg -si
cd ..
rm -rf paru

# Verify installation
paru --version
```

### 4. **Set Up Flatpak Applications**

Install essential applications via Flatpak:

```bash
# Office suite
flatpak install flathub org.libreoffice.LibreOffice

# Media player
flatpak install flathub org.videolan.VLC

# Image editor
flatpak install flathub org.gimp.GIMP

# Code editor
flatpak install flathub com.visualstudio.code

# Communication
flatpak install flathub com.discordapp.Discord
```

### 5. **Configure Automatic Updates**

Set up automatic updates for better security:

```bash
# Enable automatic Flatpak updates (requires manual setup)
# Create /etc/systemd/system/flatpak-update.service and .timer first
# OR use manual updates: flatpak update

# Manual update checking (recommended approach)
# Check for updates regularly: sudo pacman -Syu && flatpak update
```

## 🎨 Desktop Environment Customization

### KDE Plasma

**Essential customization:**
1. **System Settings** → **Appearance** → **Global Theme**
2. **Right-click desktop** → **Configure Desktop and Wallpaper**
3. **System Settings** → **Shortcuts** → **Global Shortcuts**
4. **System Settings** → **Startup and Shutdown** → **Autostart**

**Recommended widgets:**
- System Monitor
- Weather
- Application Launcher alternatives

### GNOME

**Essential customization:**
1. **Settings** → **Appearance** → **Background**
2. **Settings** → **Keyboard** → **Keyboard Shortcuts**
3. **Install GNOME Extensions**: https://extensions.gnome.org/
4. **Settings** → **Privacy** → **Screen Lock**

**Recommended extensions:**
- Dash to Dock
- AppIndicator Support
- User Themes

### XFCE

**Essential customization:**
1. **Settings** → **Appearance** → **Style**
2. **Settings** → **Desktop** → **Background**
3. **Right-click panel** → **Panel** → **Panel Preferences**
4. **Settings** → **Window Manager** → **Keyboard**

**Recommended additions:**
- Whisker Menu
- Panel plugins
- Thunar custom actions

### Hyprland

**Essential customization:**
1. **Edit config**: `~/.config/hypr/hyprland.conf`
2. **Set keybindings**: Custom key combinations
3. **Configure waybar**: `~/.config/waybar/config`
4. **Set wallpaper**: Using `swaybg` or similar

**Recommended tools:**
- `wofi` for application launcher
- `waybar` for status bar
- `swaybg` for wallpapers

## 🛠️ Development Environment Setup

### Programming Languages

**Install via Homebrew for version management:**

```bash
# Install Homebrew first
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add to PATH
echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.bashrc
source ~/.bashrc

# Install programming languages
brew install python nodejs ruby go rust
```

### Development Tools

**Via Flatpak:**
```bash
# Visual Studio Code
flatpak install flathub com.visualstudio.code

# IntelliJ IDEA
flatpak install flathub com.jetbrains.IntelliJ-IDEA-Community

# Postman
flatpak install flathub com.getpostman.Postman
```

**Via Homebrew:**
```bash
# Command line tools
brew install git-lfs kubectl docker-compose terraform

# Build tools
brew install cmake gradle maven
```

### Docker Setup

```bash
# Install Docker
sudo pacman -S docker docker-compose

# Add user to docker group
sudo usermod -aG docker $USER

# Enable Docker service
sudo systemctl enable --now docker

# Verify installation (after logout/login)
docker --version
```

## 🎮 Gaming Setup

### Steam

**Via Flatpak (recommended):**
```bash
flatpak install flathub com.valvesoftware.Steam
```

**Via pacman:**
```bash
sudo pacman -S steam
```

### Gaming Utilities

```bash
# Lutris (game management)
flatpak install flathub net.lutris.Lutris

# GameMode (performance optimization)
sudo pacman -S gamemode

# MangoHud (performance overlay)
sudo pacman -S mangohud
```

### Graphics Drivers

**NVIDIA users:**
```bash
# Install proprietary drivers
sudo pacman -S nvidia nvidia-utils nvidia-settings

# Enable early loading
sudo sed -i 's/MODULES=()/MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)/' /etc/mkinitcpio.conf
sudo mkinitcpio -p linux-zen
```

**AMD users:**
```bash
# Mesa drivers (usually pre-installed)
sudo pacman -S mesa vulkan-radeon
```

## 🔒 Security Enhancements

### Firewall Configuration

```bash
# Check firewall status
sudo firewall-cmd --state

# Allow common services
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload

# Check active zones
sudo firewall-cmd --get-active-zones
```

### SSH Setup

```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your_email@example.com"

# Start SSH agent
eval "$(ssh-agent -s)"

# Add key to agent
ssh-add ~/.ssh/id_ed25519
```

### System Monitoring

```bash
# Install monitoring tools
sudo pacman -S htop neofetch

# System information
neofetch

# Process monitoring
htop
```

## 📚 Learning Resources

### System Administration

**Essential commands:**
```bash
# System information
uname -a
hostnamectl
df -h
free -h

# Service management
sudo systemctl status service-name
sudo systemctl enable service-name
sudo systemctl start service-name

# Log viewing
journalctl -u service-name
journalctl -f  # Follow logs
```

### Package Management

**Quick reference:**
```bash
# System packages
sudo pacman -S package-name     # Install
sudo pacman -R package-name     # Remove
sudo pacman -Syu               # Update system

# Flatpak
flatpak install app-id         # Install
flatpak uninstall app-id       # Remove
flatpak update                 # Update all

# AUR (with paru)
paru -S package-name           # Install
paru -R package-name           # Remove
paru -Syu                      # Update all
```

## 🔧 Advanced User Management

### Create Additional Users

```bash
# Create new user
sudo useradd -m -G wheel,audio,video,optical,storage -s /bin/bash newuser

# Set password
sudo passwd newuser

# Enable sudo access
sudo visudo
# Uncomment: %wheel ALL=(ALL:ALL) ALL
```

### Change Default Username

**⚠️ Advanced users only:**

```bash
# Create new user first
sudo useradd -m -G wheel,audio,video,optical,storage -s /bin/bash newname

# Set password
sudo passwd newname

# Copy data from old user
sudo cp -r /home/user/* /home/newname/
sudo chown -R newname:newname /home/newname

# Login as new user and verify everything works
# Then remove old user:
sudo userdel -r user
```

## 📞 Getting Help

**If you need assistance:**
- **GitHub Issues**: https://github.com/buggerman/re-arch/issues
- **Arch Wiki**: https://wiki.archlinux.org/
- **Community**: r/archlinux, Arch Linux forums

**Useful documentation:**
- [Package Management](Package-Management)
- [Desktop Environment Configurations](Desktop-Environment-Configurations)
- [Troubleshooting](Troubleshooting)

---

*For technical details about the system architecture, see [Technical Details](Technical-Details).*