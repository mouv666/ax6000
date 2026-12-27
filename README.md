# Xiaomi AX6000 GitHub Actions build

Builds OpenWrt 25.12.7 for Xiaomi AX6000 (RA72, qualcommax/ipq50xx) with two DTS changes applied: 8-bit NAND ECC for the 128-byte-OOB unit and PR #27928 `ubi.mtd=rootfs` deduplication.

## Usage

1. Create a new **public** GitHub repository.
2. Upload the `.github` folder from this directory.
3. Open **Actions** -> **Build OpenWrt 25.12.7 for Xiaomi AX6000 (dual fix)**.
4. Click **Run workflow**.
5. When it finishes, download the `openwrt-25.12.7-ax6000-dual-fix` artifact.

Build time is roughly 2 to 5 hours on a standard 4-core GitHub runner. No secrets are needed.

The workflow clones `openwrt/openwrt` at tag `v25.12.7`, applies the AX6000 NAND ECC and bootargs DTS changes at the 25.12 path, selects only the AX6000 device, builds both the initramfs and sysupgrade images, and uploads them plus SHA256.
