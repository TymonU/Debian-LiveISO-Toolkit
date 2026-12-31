# Debian-LiveISO-Toolkit
Build a bootable Debian 13 (trixie) live ISO from the system you are running right now. No GUI or zenity GUI options.

`makelive` is a simplified take on the idea behind Remastersys. It copies your installed system into a squashfs image, adds BIOS and UEFI boot loaders, and packs everything into a hybrid ISO that boots from a USB stick or a VM.

## Features

- Two modes: a scrubbed, shareable ISO (`dist`) or a full clone of your system (`backup`). 
- Boots on both BIOS (ISOLINUX) and UEFI (GRUB, 32-bit and 64-bit).
- Creates a live user with autologin for LightDM, GDM3 or SDDM, with a configurable session such as XFCE.
- Optional Calamares GUI installer, added to the live ISO only. Your host system is not changed.
- First-boot cleanup on the installed system: removes the live user, autologin settings and Calamares.
- Optional restore of root login on the installed system.
- Removes saved Wi-Fi networks, SSH host keys, private keys, mail spools and other secrets from shareable builds.

## Requirements

- Debian 13 (trixie) with the desktop and display manager you want to ship.
- Root access (`sudo`).
- Free disk space in your home folder. A full backup needs roughly 2.2 times the space used on `/`.
- Internet access during the build (to install build tools and, if enabled, Calamares).
- Zenity and polkit if you use the GUI

The script installs its own build dependencies: `rsync`, `squashfs-tools`, `xorriso`, `isolinux`, `syslinux-common`, GRUB tools, `mtools`, `dosfstools`, `live-boot`, `live-config` and a few more.

## Quick start

```bash
git clone https://github.com/YOUR-USERNAME/makelive.git
cd makelive
chmod +x makelive
nano makelive          # edit the settings block at the top
sudo ./makelive
```
The finished ISO is written to your home folder as `debian-live.iso` (the name is configurable).

## GUI (makeliveGUI)

`makeliveGUI` is a simple graphical front-end for `makelive`, built with zenity. It asks the same questions as the settings table and then builds the ISO while showing a progress bar.

It walks you through these steps: (Anything left as-is or blank will fall to default)

1. Choose **Full backup** or **Shareable ISO**.
2. Enter the ISO name and volume label. For a shareable ISO, also enter the live hostname, user name and password (the password is asked twice).
3. For a shareable ISO, pick the display manager (only installed ones are listed) and the desktop session (detected automatically).
4. Tick the checkboxes for the Calamares installer and for restoring root login.
5. Confirm and build. The progress bar shows each stage, and a final message shows where the ISO was saved.

### GUI requirements

- `makeliveGUI` and `makelive` in the same folder, both executable.
- `zenity` for the dialogs.
- `pkexec` (from `polkit`) and a running polkit authentication agent, so the build can ask for your password and run as root.

Install them with:

```bash
sudo apt install zenity
```

If `pkexec true` gives an "authentication agent" error, install one for your desktop (for example `lxpolkit`) and add it to your session autostart. As an alternative, start the GUI as root with `sudo ./makeliveGUI` and it will skip `pkexec`.

### Running it

```bash
chmod +x makelive makeliveGUI
./makeliveGUI
```

The finished ISO is written to your home folder as `debian-live.iso` (the name is configurable).



### Writing the ISO to a USB stick

The ISO is a hybrid image, so it can be written straight to a USB stick.

**Graphical tools** (the easiest option):

- [Balena Etcher](https://etcher.balena.io/)
- GNOME Disks (Restore Disk Image)
- Rufus on Windows (choose DD Image mode when asked)

Other image-to-USB tools should work as well. Pick the ISO, pick the USB stick, and write it.

**Command line:** replace `/dev/sdX` with your USB device and double-check it with `lsblk`, because this erases the target.

```bash
sudo dd if=~/debian-live.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

Always test a new ISO in a VM (QEMU or VirtualBox) in both BIOS and UEFI modes before relying on it.

## Settings

Edit these variables at the top of the script.

| Variable | Default | Description |
|---|---|---|
| `MODE` | `dist` | `dist` for a shareable ISO, `backup` for a full clone of your system |
| `HOSTNAME_LIVE` | `debian-live` | Hostname of the live system (dist only) |
| `USERNAME_LIVE` | `user` | Live user name, lowercase only (dist only) |
| `PASSWORD_LIVE` | `live` | Live user password (dist only) |
| `DISPLAY_MANAGER` | `lightdm` | `lightdm`, `gdm3` or `sddm` (dist only). It must already be installed |
| `SESSION` | `xfce` | Session name without `.desktop`, as listed in `/usr/share/xsessions` (dist only) |
| `INSTALL_CALAMARES` | `yes` | Add the Calamares GUI installer to the live ISO only (dist only) |
| `ENABLE_ROOT` | `no` | Restore root login after installation (dist only) |
| `ISONAME` | `debian-live` | Output file name (without `.iso`) |
| `LABEL` | `DEBLIVE` | ISO volume label |

## Modes

### dist (shareable)

Use this to hand the ISO to other people.

- `/home` and `/root` are not copied.
- Host user accounts are removed from the image and a fresh live user is created.
- Saved Wi-Fi networks, SSH host keys, private TLS keys, VPN configs, mail spools, database folders, Bluetooth pairings and similar secrets are left out.
- Autologin is configured for the display manager you choose.
- Calamares is installed in the image only, so your own system stays clean.

### backup (full clone)

Use this to make a private copy of your own machine.

- Everything is copied, including `/home`, `/root`, passwords, Wi-Fi credentials, SSH keys and mail.
- Existing users and passwords are kept. You log in with your normal account.
- No live user, no autologin, no Calamares.
- The ISO file is created with `600` permissions. Treat it like a disk image of your computer and keep it private.

## After installation (dist mode)

When the system is installed with Calamares, a one-time service (`live-cleanup.service`) runs on first boot. It:

- removes the live user, its sudo rule and the autologin configuration;
- purges Calamares and its settings;
- optionally restores root login if `ENABLE_ROOT=yes`, using the same password as the account you created in the installer, and removes the PAM rule that blocks root at the graphical login;
- deletes itself.

The service only runs when the installer created a different regular user. Pick a different user name than `USERNAME_LIVE` in the installer, or the live account will not be removed.

## Restoring a backup to a system

A backup ISO has no installer. To restore it, boot the ISO and copy the system to a disk by hand. This erases the target disk.

1. Boot the backup ISO and log in with your normal account. Open a terminal and become root:

```bash
sudo -i
lsblk
```

2. Partition the target disk. Replace `/dev/sdX` with your disk.

   UEFI: one EFI System Partition (about 512 MB, FAT32) and one root partition (ext4).

   BIOS (legacy): one root partition (ext4). On a GPT disk, also create a 1 MB `bios_grub` partition.

```bash
fdisk /dev/sdX            # or gdisk / cfdisk
```

3. Create file systems. The examples assume `/dev/sdX1` is the EFI partition and `/dev/sdX2` is root. Adjust to your layout.

```bash
mkfs.vfat -F32 /dev/sdX1
mkfs.ext4 /dev/sdX2
```

4. Mount the target.

```bash
mount /dev/sdX2 /mnt
mkdir -p /mnt/boot/efi
mount /dev/sdX1 /mnt/boot/efi      # UEFI only
```

5. Copy the system. Copying from the read-only squashfs gives you the pristine backup, without any changes made in the live session. Check the path with `ls /run/live/rootfs/`.

```bash
rsync -aAXH --info=progress2 /run/live/rootfs/filesystem.squashfs/ /mnt/
```

6. Create `/etc/fstab`. The backup ships an empty one, so write entries using the UUIDs of your new partitions.

```bash
blkid /dev/sdX1 /dev/sdX2
nano /mnt/etc/fstab
```

Example `fstab`, with your own UUIDs:

```text
UUID=<root-uuid>  /          ext4  defaults,errors=remount-ro  0  1
UUID=<efi-uuid>   /boot/efi  vfat  umask=0077                   0  1
```

   If the original system used swap, LUKS or LVM, recreate those entries and `/etc/crypttab` yourself. A stale `resume=` entry in `/etc/initramfs-tools/conf.d/resume` makes boot wait, so delete it if you moved swap.

7. Enter the new system and install the boot loader.

```bash
for d in dev dev/pts proc sys run; do mount --bind /$d /mnt/$d; done
chroot /mnt /bin/bash
```

   Inside the chroot, on UEFI:

```bash
mount -a
update-initramfs -u -k all
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=debian
update-grub
```

   Inside the chroot, on BIOS:

```bash
update-initramfs -u -k all
grub-install /dev/sdX
update-grub
```

8. Exit, unmount and reboot. Remove the USB stick.

```bash
exit
umount -R /mnt
reboot
```

To restore only some files, boot the ISO and copy them from `/run/live/rootfs/filesystem.squashfs/` (for example `home/youruser/`) to the target.

If the restored system drops to a `GRUB>` prompt on UEFI, boot it from the ISO again and repeat step 7. Make sure the EFI partition is mounted at `/boot/efi` first.

## Security notes

- A `backup` ISO contains your passwords (as hashes), Wi-Fi keys, SSH keys and personal files. Do not upload or share it.
- Review the exclude lists in the script before publishing a `dist` ISO. Add paths for anything specific to your system, such as custom API keys in `/opt`, `/srv` or `/usr/local`.
- To scan a `dist` image for leftovers, mount it and search it:

```bash
sudo grep -rIlE "psk=|password|BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY" /path/to/mounted/image/etc | head -50
```

- Enabling root login at the graphical login screen (`ENABLE_ROOT=yes`) lowers security. Leave it `no` unless you need it.

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `env: 'LIVE_USER': No such file or directory` | Use the current script. Older versions passed chroot variables incorrectly. |
| Calamares: `grub-efi has no installation candidate` | The image must keep apt package lists and include `/boot`. Both are fixed in the current script. The machine you install on needs internet access. |
| No autologin | Check that `DISPLAY_MANAGER` matches the display manager installed on the build system, and that `SESSION` matches a file in `/usr/share/xsessions`. |
| Live user or Calamares still present after install | Choose a different user name in the installer than `USERNAME_LIVE`, then check `systemctl status live-cleanup.service`. |
| Build fails partway | Run `mount \| grep LIVE_BOOT` to make sure nothing is left mounted, then run the script again. It cleans its work folder at the start. |

## Notes

- Only Debian 13 with systemd is targeted. KDM is not supported because it is no longer packaged in Debian.
- Gdm3 with a non-default or Wayland session is the least tested path.
- The script works from a copy of the running system, so make sure the build machine is in the state you want to ship.

## License

GPL 3.0 - Freely distributible. Do what you want.

## Credits

Written by Christopher Stonich. Inspired by Remastersys and the Debian Live project.

## Plans

- Make an installable Debian Package with menu link.
