# Xiaomi AX6000 GitHub Actions build

Builds OpenWrt 25.12.5 for Xiaomi AX6000 (RA72, qualcommax/ipq50xx) with the PR #27928 DTS change applied.

## Usage

1. Create a new **public** GitHub repository.
2. Upload the `.github` folder from this directory.
3. Open **Actions** -> **Build OpenWrt 25.12.5 for Xiaomi AX6000 (fixed)**.
4. Click **Run workflow**.
5. When it finishes, download the `openwrt-25.12.5-ax6000-fixed` artifact.

Build time is roughly 2 to 5 hours on a standard 4-core GitHub runner. No secrets are needed.

The workflow clones `openwrt/openwrt` at tag `v25.12.5`, applies the AX6000 DTS change at its 25.12 path, selects only the AX6000 device, builds, and uploads the sysupgrade image plus SHA256.
