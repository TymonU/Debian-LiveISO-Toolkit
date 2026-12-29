# Debian-LiveISO-Toolkit
Fully updated for Debian 13 "trixie"

1) Ensure all these dependcies are installed and your user has sudo. The script does it automatically as well.

  'sudo apt update'
  
  'sudo apt install -y rsync squashfs-tools xorriso isolinux syslinux-common grub-pc-bin grub-efi-amd64-bin grub-efi-ia32-bin grub-common mtools dosfstools live-boot live-config live-config-systemd initramfs-tools sudo user-setup'

2) Download the makelive bash script and make it executable
 'chmod +x makelive'

3) Change the settings at the top of the script according to your liking and/or needs

4) Run the script
  'sudo ./makelive'

The ISO can be put on a usbstick easily with Belena Etcher. It will show up in your users home folder.

If you would like to preserve your users settings for the live user and new users, just copy your hidden configuration folders to /etc/skel
I might automate this step later.

All settings and personal information files are not preserved. This is for making an ISO of your current setup that you can share.

Enjoy!

Note that I do not update this often. Before today, Dec 28th, 2026, the last update was over 4 years ago.

Most recent updates cleaned up the installer and live user as well as fixed a couple bugs with the installer. 
All is well now!
