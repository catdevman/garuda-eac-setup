# garuda-eac-setup

Reversible, phased automation for running **CachyOS's signed Easy Anti-Cheat (Linux v2) stack** (`linux-cachyos-eac` + `systemd-boot-cachyos-signed` + `cachyos-eac-signing-key`) as a dedicated secondary UEFI boot entry alongside a standard **Garuda Linux** (GRUB + Btrfs + `dracut`) installation.

Your daily Garuda GRUB setup stays the default boot entry and remains untouched; when you want to play an EAC v2 title, you run one command (`garuda-eac-manager boot-eac --reboot`) to boot into the signed `CachyOS EAC` entry once, and any normal reboot afterward returns to Garuda.

---

## Why This Exists (Key Garuda / Hardware Caveats Handled)

1. **Does not override Garuda/Arch packages:** Instead of running `cachyos-repo.sh` (which places `[cachyos-v3]` above `[core]`/`[extra]` and replaces hundreds of system packages), `[cachyos]` is appended at the **bottom** of `/etc/pacman.conf` so `pacman` only pulls the explicit EAC packages.
2. **Preserves CachyOS's kernel signature:** `sbctl` signs Garuda's GRUB and Garuda's kernels (`vmlinuz-linux*`) so your daily install boots with Secure Boot enabled, while **explicitly skipping** `vmlinuz-linux-cachyos-eac` so CachyOS's EAC signature stays intact.
3. **Handles GRUB 2.16 + Secure Boot (`shim_lock` & module lockdown):** Under Secure Boot, GRUB blocks dynamic `.mod` loading (`insmod`), which otherwise drops you to `grub rescue>`. `setup-sb` reinstalls Garuda's GRUB with `--disable-shim-lock` and all required modules (`btrfs`, `zstd`, `normal`, `linux`, `gfxterm`, `tpm`, etc.) baked directly into `grubx64.efi`, mirrors it to `EFI/boot/bootx64.efi`, and signs both.
4. **Protects GPU GOP & Windows dual-boot:** Enrolls `sbctl` keys with `-m` (`--microsoft`) so discrete GPU UEFI Option ROMs (e.g., AMD/NVIDIA GOP) and Windows Boot Manager continue working under Secure Boot.
5. **Works with small 300 MiB ESPs + `dracut`:** Garuda stores kernels/initramfs on Btrfs `/boot`, whereas `systemd-boot` reads from the FAT32 ESP (`/boot/efi`). This script copies **only** `vmlinuz-linux-cachyos-eac`, a single non-fallback `dracut` initramfs, and CPU microcode (~95 MiB total) to `/boot/efi/cachyos-eac/`, and installs a pacman hook to keep them synced on kernel updates without filling the ESP with fallback images.
6. **Applies EAC v2 kernel hardening only to the EAC entry:** Adds `amd_iommu=on`, `intel_iommu=on` *(EAC v2's cmdline check looks for `intel_iommu=on` even on AMD CPUs, where the kernel safely ignores it)*, `iommu.passthrough=0`, `sysctl.kernel.kexec_load_disabled=1`, `lockdown=integrity`, `lsm=landlock,lockdown,yama,integrity,bpf`, and `module.sig_enforce=1` exclusively to the dedicated `CachyOS EAC` `systemd-boot` entry without changing your daily Garuda GRUB command line.
7. **Full forward & backward rollback:** Every OS phase has a matching `rollback-*` subcommand backed by a Phase 0 Snapper snapshot and `/boot/efi` + `pacman.conf` backup.

---

## Prerequisites

- **64-bit UEFI** system running Garuda Linux (or Arch with GRUB + `dracut`/`mkinitcpio`)
- **TPM 2.0** (AMD fTPM or Intel PTT) — *up-to-date motherboard BIOS strongly recommended*
- **IOMMU** enabled in BIOS (AMD-Vi / Intel VT-d)
- **Secure Boot** capable UEFI firmware
- **~150 MiB+ free** on your EFI System Partition (`/boot/efi` or `/efi`)
- **No unsigned DKMS modules required for EAC sessions** (AMD/Intel GPUs use in-tree drivers; NVIDIA users should additionally install `linux-cachyos-eac-nvidia-open` or `linux-cachyos-eac-nvidia-580xx`)

---

## Installation

```bash
git clone https://github.com/catdevman/garuda-eac-setup.git
cd garuda-eac-setup
chmod +x garuda-eac-manager
./garuda-eac-manager preflight
```

Running `./garuda-eac-manager` automatically creates `~/.local/bin` and symlinks `garuda-eac-manager` there if needed (ensure `~/.local/bin` is in your `PATH`), so subsequent commands can be run directly as `garuda-eac-manager <command>`.

---

## Step-by-Step Workflow

> **Safety guarantee:** At any point, disabling Secure Boot in BIOS immediately boots your untouched Garuda GRUB setup.

### Phase 0 — Snapshot & Boot Backup
```bash
garuda-eac-manager backup
```
Creates a Snapper `root` snapshot and backs up `/boot/efi`, `/etc/pacman.conf`, `/etc/default/grub`, and `efibootmgr -v` to `/var/backups/eac-rollback/`.

### Phase 1 — BIOS Prep *(Manual)*
1. *(Recommended)* Update your motherboard BIOS to the latest stable version.
   - *Note:* BIOS updates on many boards (especially MSI) wipe Linux NVRAM boot entries; if `/EFI/Microsoft` is still on your ESP, the board may jump straight to Windows Boot Manager instead of falling back to `EFI/boot/bootx64.efi`.
2. Reboot into BIOS (`systemctl reboot --firmware-setup`):
   - Enable **TPM 2.0** (AMD CPU fTPM / Intel PTT)
   - Confirm **IOMMU** is enabled
   - Enter **Secure Boot Setup Mode** (set Secure Boot Mode to *Custom* → disable *Factory Key Provision* if present → *Delete/Clear all Secure Boot variables*), keeping **Secure Boot = Disabled** for now.
   - *MSI BIOS tip:* Deleting Secure Boot keys triggers an immediate reboot that discards unsaved changes. First set **AMD CPU fTPM = Enabled** and **Secure Boot Mode = Custom**, press **F10** to save and re-enter BIOS, then set **Factory Key Provision = Disabled** and delete the keys.
3. Boot back into Garuda and confirm with:
   ```bash
   garuda-eac-manager preflight
   ```

### Phase 2 — Add `[cachyos]` Repo & Install EAC Stack
```bash
garuda-eac-manager install-repo
```
*(NVIDIA users: also install `sudo pacman -S linux-cachyos-eac-nvidia-open` after this step.)*

### Phase 3 — Enroll Secure Boot Keys & Sign Garuda GRUB/Kernels
```bash
garuda-eac-manager setup-sb
```

### Phase 4 — Install Signed `systemd-boot` & Dedicated EAC Entry
```bash
garuda-eac-manager setup-boot
```
> *Note:* The pacman hook installed by `setup-boot` automatically syncs `linux-cachyos-eac` and CPU microcode updates to the ESP, but does **not** overwrite `/EFI/cachyos-eac/systemd-bootx64.efi` when `systemd-boot-cachyos-signed` is upgraded. If `systemd-boot-cachyos-signed` receives an important update later, re-run `garuda-eac-manager setup-boot` to refresh the EFI binary on the ESP.

Test-boot into `CachyOS EAC` **once before enabling Secure Boot**:
```bash
garuda-eac-manager boot-eac --reboot
```

### Phase 5 — Enable Secure Boot & Verify *(Manual BIOS + Verify)*
1. Reboot into BIOS (`systemctl reboot --firmware-setup`) → set **Secure Boot = Enabled** → Save & Exit.
   - **REQUIRED on MSI boards (`FQ0001`):** Set **Secure Boot Preset = Maximum Security** (or under **Image Execution Policy**, set **Removable Media** and **Fixed Media** to **Deny Execute**). Otherwise MSI firmware skips recording the CachyOS EAC CA into TPM PCR 7, causing EAC v2 to reject the boot with *"This system's boot keys are not among them"*.
2. Confirm your normal Garuda GRUB entry boots cleanly with Secure Boot on.
3. Boot into EAC once and verify:
   ```bash
   garuda-eac-manager boot-eac --reboot
   # Once booted into linux-cachyos-eac:
   garuda-eac-manager verify
   ```

---

## Rollback Reference

| Phase | Forward Command | Rollback Command |
| :--- | :--- | :--- |
| **Phase 0** | `garuda-eac-manager backup` | Remove `/var/backups/eac-rollback/` and Snapper snapshot |
| **Phase 1** | BIOS: fTPM + Setup Mode | BIOS: *Restore Factory Keys*, keep Secure Boot Disabled |
| **Phase 2** | `garuda-eac-manager install-repo` | `garuda-eac-manager rollback-repo` |
| **Phase 3** | `garuda-eac-manager setup-sb` | `garuda-eac-manager rollback-sb` |
| **Phase 4** | `garuda-eac-manager setup-boot` | `garuda-eac-manager rollback-boot` |
| **Phase 5** | BIOS: Enable Secure Boot | BIOS: Disable Secure Boot |
| **All OS Phases** | — | `garuda-eac-manager rollback-all` |
