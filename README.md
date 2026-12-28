# Debian-LiveISO-Toolkit
Fully updated for Debian 13 "trixie"

1) Ensure all these dependcies are installed
 
'''
apt-get update
'''
 
'''
apt-get install -y rsync squashfs-tools xorriso isolinux syslinux-common grub-pc-bin grub-efi-amd64-bin grub-efi-ia32-bin grub-common mtools dosfstools live-boot live-config live-config-systemd initramfs-tools sudo user-setup
'''

2) Change the variables to your liking or needs in the script in this section:

'''
# ---------- Settings ----------
HOSTNAME_LIVE=debian-live
USERNAME_LIVE=debian-user     # lowercase only
PASSWORD_LIVE=password        # password for the live user
ISONAME=debian-live
LABEL=DEBLIVE
DISPLAY_MANAGER=lightdm       # lightdm | gdm3 | sddm  (must be installed on this system)
SESSION=xfce                  # session name without .desktop (xfce, plasma, gnome, ...)
INSTALL_CALAMARES=yes         # yes/no: add the GUI installer to the live ISO only
# ------------------------------
'''

The ISO can be put on a usbstick easily with Belena Etcher.

Enjoy!
