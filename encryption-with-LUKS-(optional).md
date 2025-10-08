**If you chose to enable LUKS encryption during the arch setup this guide may be helpful to get TPM auto-login configured.**

**🔐 Arch Linux + LUKS + TPM2 Auto-Unlock with Clevis**

**1. Find your encrypted partition**

List block devices:

 - lsblk

Look for the partition that holds your encrypted root.

Example: nvme0n1p2 with a crypt or root mapping underneath.

That’s the device you’ll use in commands below (replace /dev/nvme0n1p2 if different).

**2. Install required packages**

From official repos:

 - sudo pacman -Syu --needed clevis tpm2-tools tpm2-tss base-devel


From AUR (hook package for mkinitcpio):

- yay -S mkinitcpio-clevis-hook


**3. Bind TPM2 to your LUKS container**

Replace /dev/nvme0n1p2 with your encrypted partition:

 - sudo clevis luks bind -d /dev/nvme0n1p2 tpm2 '{}'
 - sudo clevis luks list -d /dev/nvme0n1p2

**4. Configure mkinitcpio hooks**

 - Edit /etc/mkinitcpio.conf and set HOOKS like this (order matters):

 - HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block clevis encrypt filesystems fsck)

**5. Rebuild initramfs**
 - sudo mkinitcpio -P

**6. Reboot**

Your system should now unlock the LUKS container automatically using TPM2.
If TPM2 unlock fails, you’ll still be prompted for your passphrase.