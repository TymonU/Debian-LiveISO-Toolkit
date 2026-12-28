# Debian-LiveISO-Toolkit
Fully updated for Debian 13 "trixie"

1) Ensure all these dependcies are installed and your user has sudo

'sudo apt update'
  
'sudo apt install -y rsync squashfs-tools xorriso isolinux syslinux-common grub-pc-bin grub-efi-amd64-bin grub-efi-ia32-bin grub-common mtools dosfstools live-boot live-config live-config-systemd initramfs-tools sudo user-setup'

2) Download the makelive bash script and make it executable
 'chmod +x makelive'

3) Change the settings at the top of the script according to your liking and/or needs

4) Run the script
 'sudo ./makelive'

The ISO can be put on a usbstick easily with Belena Etcher. It will show up in your users home folder.

If you would like to preserve your users settings for the live user and new users, just copy your hidden configuration folders to /etc/skel

Enjoy!
