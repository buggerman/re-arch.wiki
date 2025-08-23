```
██████╗ ███████╗      █████╗ ██████╗  ██████╗██╗  ██╗
██╔══██╗██╔════╝     ██╔══██╗██╔══██╗██╔════╝██║  ██║
██████╔╝█████╗  ████╗███████║██████╔╝██║     ███████║
██╔══██╗██╔══╝  ╚═══╝██╔══██║██╔══██╗██║     ██╔══██║
██║  ██║███████╗     ██║  ██║██║  ██║╚██████╗██║  ██║
╚═╝  ╚═╝╚══════╝     ╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝
```

# RE-ARCH Troubleshooting

Comprehensive solutions for common issues encountered during RE-ARCH installation and usage.

## 🔍 Advanced Troubleshooting Matrix

| Issue Category | Symptoms | Diagnostic Commands | Solutions |
|---------------|----------|-------------------|-----------|
| **Boot Failure** | Black screen, no GRUB menu | `lsblk`, `efibootmgr -v`, `fdisk -l` | GRUB reinstall, EFI repair, check boot order |
| **Display Issues** | No desktop after login | `journalctl -u sddm -u gdm -u lightdm`, `systemctl status display-manager` | Driver issues, service problems, X11 fallback |
| **Audio Problems** | No sound output | `pactl list sinks`, `systemctl --user status pipewire` | PipeWire restart, device selection, permissions |
| **Network Failure** | No connectivity | `ip addr`, `systemctl status NetworkManager`, `nmcli dev status` | Driver issues, service restart, WiFi setup |
| **Package Errors** | Install/update failures | `pacman -Syu`, `pacman -Qdt`, `paccache -r` | Mirror update, orphan cleanup, cache clear |
| **Snapshot Issues** | Boot/rollback problems | `snapper list`, `grub-mkconfig -o /boot/grub/grub.cfg` | Snapshot repair, GRUB regeneration |

## 🚨 Installation Issues

### archinstall Fails

**Common Symptoms:**
- Package download failures
- Network connectivity issues
- Disk partitioning errors
- Configuration validation failures

**Solutions:**

1. **Check Internet Connection:**
   ```bash
   ping -c 3 google.com
   ping -c 3 archlinux.org
   ```

2. **Update System Clock:**
   ```bash
   timedatectl set-ntp true
   ```

3. **Refresh Package Database:**
   ```bash
   pacman -Sy
   ```

4. **Check Disk Space:**
   ```bash
   lsblk
   df -h
   ```

5. **Verify Disk Device:**
   ```bash
   lsblk
   fdisk -l
   # Update config if your disk isn't /dev/sda
   ```

6. **Try Alternative URLs:**
   ```bash
   # If GitHub is blocked
   archinstall --config-url https://re-arch.xyz/config-kde.json --creds-url https://re-arch.xyz/creds.json
   ```

### re-arch-lite.sh Fails

**Common Symptoms:**
- Service enablement failures
- Package installation errors
- Permission issues
- Configuration failures

**Solutions:**

1. **Verify You're in Chroot:**
   ```bash
   # You should see (chroot) in prompt
   ls /mnt  # Should show your root filesystem
   ```

2. **Check Internet in Chroot:**
   ```bash
   ping -c 3 google.com
   ```

3. **Verify User Account:**
   ```bash
   cat /etc/passwd | grep -v root
   # Should show your user account
   ```

4. **Manual Service Check:**
   ```bash
   systemctl status sddm.service
   systemctl status gdm.service
   systemctl status lightdm.service
   ```

5. **Check for Missing Packages:**
   ```bash
   pacman -Q | grep -E "(sddm|gdm|lightdm)"
   ```

## 🚨 Boot Issues

### System Won't Boot

**Symptoms:**
- Black screen after GRUB
- Boot loops
- Emergency shell
- No display manager

**Solutions:**

1. **Boot from Arch ISO and Check Logs:**
   ```bash
   # Mount your system
   mount /dev/sdXY /mnt  # Replace with your root partition
   mount /dev/sdXZ /mnt/boot  # Replace with your boot partition
   
   # Check logs
   arch-chroot /mnt
   journalctl -b -1  # Previous boot logs
   ```

2. **Verify Boot Configuration:**
   ```bash
   # Check GRUB config
   cat /boot/grub/grub.cfg | grep -A 5 -B 5 "Arch Linux"
   
   # Regenerate GRUB config
   grub-mkconfig -o /boot/grub/grub.cfg
   ```

3. **Check Display Manager:**
   ```bash
   systemctl status sddm.service
   systemctl status gdm.service
   systemctl status lightdm.service
   
   # Enable correct display manager
   systemctl enable sddm.service  # For KDE
   systemctl enable gdm.service   # For GNOME
   systemctl enable lightdm.service  # For XFCE/Hyprland
   ```

### Boot to Emergency Shell

**Solutions:**

1. **Check Root Filesystem:**
   ```bash
   fsck /dev/sdXY  # Replace with your root partition
   ```

2. **Mount Root and Continue Boot:**
   ```bash
   mount /dev/sdXY /sysroot
   exit
   ```

3. **Check for Btrfs Issues:**
   ```bash
   btrfs filesystem show
   btrfs filesystem check /dev/sdXY
   ```

## 🚨 Desktop Environment Issues

### Login Screen Won't Appear

**Solutions:**

1. **Check Display Manager Status:**
   ```bash
   systemctl status sddm.service
   systemctl status gdm.service
   systemctl status lightdm.service
   ```

2. **Restart Display Manager:**
   ```bash
   systemctl restart sddm.service  # Or gdm/lightdm
   ```

3. **Check Graphics Drivers:**
   ```bash
   lspci | grep -i vga
   pacman -Q | grep -i mesa
   ```

### Desktop Won't Load After Login

**Solutions:**

1. **Check Desktop Environment Installation:**
   ```bash
   # For KDE
   pacman -Q | grep plasma
   
   # For GNOME
   pacman -Q | grep gnome
   
   # For XFCE
   pacman -Q | grep xfce
   
   # For Hyprland
   pacman -Q | grep hyprland
   ```

2. **Try Different Session:**
   - Select different session type at login screen
   - Try X11 instead of Wayland or vice versa

3. **Check User Permissions:**
   ```bash
   groups username  # Should include necessary groups
   ```

### Audio Not Working

**Solutions:**

1. **Check PipeWire Status:**
   ```bash
   systemctl --user status pipewire.service
   systemctl --user status pipewire-pulse.service
   ```

2. **Restart Audio Services:**
   ```bash
   systemctl --user restart pipewire.service
   systemctl --user restart pipewire-pulse.service
   ```

3. **Check Audio Devices:**
   ```bash
   pactl list short sinks
   pactl list short sources
   ```

## 🚨 Package Management Issues

### Flatpak Not Working

**Solutions:**

1. **Check Flatpak Installation:**
   ```bash
   flatpak --version
   flatpak remote-list
   ```

2. **Add Flathub Repository:**
   ```bash
   flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
   ```

3. **Update Flatpak:**
   ```bash
   flatpak update
   ```

### AUR Helper Issues

**Solutions:**

1. **Install paru Manually:**
   ```bash
   # Install base-devel if missing
   sudo pacman -S base-devel
   
   # Clone and build paru
   git clone https://aur.archlinux.org/paru.git
   cd paru
   makepkg -si
   ```

2. **Check Build Dependencies:**
   ```bash
   sudo pacman -S base-devel git
   ```

## 🚨 System Recovery

### Boot from Snapshot

**If system is broken, use snapshot recovery:**

1. **Boot from GRUB Snapshot Menu:**
   - Select "Arch Linux snapshots" in GRUB
   - Choose a working snapshot
   - Boot from it

2. **Make Snapshot Default:**
   ```bash
   # After booting from snapshot
   sudo snapper rollback
   sudo grub-mkconfig -o /boot/grub/grub.cfg
   ```

### Complete System Recovery

**If snapshots don't work:**

1. **Boot from Arch ISO:**
   ```bash
   # Mount your system
   mount /dev/sdXY /mnt
   mount /dev/sdXZ /mnt/boot
   
   # Enter chroot
   arch-chroot /mnt
   
   # Re-run optimization
   curl -fsSL https://re-arch.xyz/re-arch-lite.sh | bash
   ```

2. **Reinstall Desktop Environment:**
   ```bash
   # For KDE
   sudo pacman -S plasma-desktop sddm
   
   # For GNOME
   sudo pacman -S gnome-shell gdm
   
   # For XFCE
   sudo pacman -S xfce4 lightdm
   
   # For Hyprland
   sudo pacman -S hyprland lightdm
   ```

## 🚨 Network Issues

### No Internet After Installation

**Solutions:**

1. **Check Network Manager:**
   ```bash
   systemctl status NetworkManager
   systemctl enable NetworkManager
   systemctl start NetworkManager
   ```

2. **Connect to WiFi:**
   ```bash
   nmcli device wifi connect "NetworkName" password "password"
   ```

3. **Check DNS Resolution:**
   ```bash
   cat /etc/resolv.conf
   ping -c 3 8.8.8.8
   ```

## 📞 Getting Additional Help

**If these solutions don't work:**

1. **Check System Logs:**
   ```bash
   journalctl -b    # Current boot
   journalctl -b -1 # Previous boot
   journalctl -u servicename  # Specific service
   ```

2. **Create Support Request:**
   - **GitHub Issues**: https://github.com/buggerman/re-arch/issues
   - Include relevant log output
   - Specify your desktop environment
   - List steps already tried

3. **Community Resources:**
   - **Arch Wiki**: https://wiki.archlinux.org/
   - **Forums**: r/archlinux, Arch Linux forums
   - **IRC**: #archlinux on Libera.Chat

4. **Essential Debug Information:**
   ```bash
   # Include this info in support requests
   uname -a
   lsb_release -a
   systemctl --failed
   journalctl -p err -b
   ```

---

*For installation steps, see the [Installation Guide](Installation-Guide).*