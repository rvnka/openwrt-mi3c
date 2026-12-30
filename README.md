# OpenWrt for Xiaomi Mi WiFi 3C

GitHub Actions workflow to build optimized, custom official OpenWrt firmware image for the Xiaomi Mi WiFi 3C.

## Build Specifications
- **Target Device:** Xiaomi Mi WiFi 3C (`ramips / mt76x8`)
- **Base Version:** OpenWrt Stable Release (`25.12.7`)
- **Included Packages:** LuCI web interface (`luci`, `luci-base`), SQM/QoS (`luci-app-sqm`), Wi-Fi support (`wpad-basic-mbedtls`, `iw`, `wifi-scripts`), PPPoE modules (`ppp`, `ppp-mod-pppoe`), and IPv6/DHCPv6 stack (`odhcp6c`, `odhcpd-ipv6only`).
- **Optimizations:** Strictly tuned below the 7.7 MB (`7,733,248 bytes`) safe threshold for direct flashing from OEM stock firmware, with Wi-Fi enabled by default*.

\* The default Wi-Fi network is open (no password). Set a Wi-Fi and root password right after flashing.

## Latest Build
| Field | Value |
| --- | --- |
| OpenWrt release | [`25.12.7`](https://github.com/rvnka/openwrt-mi3c/releases/tag/openwrt-25.12.7-mi3c) |
| Image | `openwrt-25.12.7-ramips-mt76x8-xiaomi_miwifi-3c-squashfs-sysupgrade.bin` |
| Size | 6422801 bytes (6.13 MiB) |
| OEM limit headroom | 1310447 bytes (83.1% of 7733248 used) |
| Custom packages | `luci luci-app-sqm` (154 total) |
| SHA-256 | `67d5dd92ef119eeb9667b3432626d3da1035f9f0cfb2a3d66244f2e0fedb211c` |
| Built | 2026-12-30 08:01 UTC |

Download: [`openwrt-25.12.7-ramips-mt76x8-xiaomi_miwifi-3c-squashfs-sysupgrade.bin`](https://github.com/rvnka/openwrt-mi3c/releases/download/openwrt-25.12.7-mi3c/openwrt-25.12.7-ramips-mt76x8-xiaomi_miwifi-3c-squashfs-sysupgrade.bin)

---

## Initial Installation Instructions (From Stock Xiaomi Firmware)
1. **Gain Telnet Access:** Use [OpenWRTInvasion](https://github.com/acecilia/OpenWRTInvasion) to exploit and open a telnet session on your router (IP: `192.168.31.1`, User: `root`, Password: `root`).
2. **Connect via Telnet:** Open your terminal or a telnet client and connect to the router.
3. **Backup Partitions (Crucial):** Run the following command to **back up** your flash partitions, then **transfer `/tmp/mtd0` to your computer via FTP**:

   ```sh
   dd if=/dev/mtd0 of=/tmp/mtd0
   ```

4. **Upload Firmware:** Transfer the downloaded `.bin` file to the `/tmp` directory on the router using FTP.
5. **Flash OpenWrt:** Execute the following commands to install OpenWrt onto the primary OS partition:

   ```sh
   mtd erase OS1
   mtd erase OS2
   mtd -r write /tmp/openwrt-25.12.7-ramips-mt76x8-xiaomi_miwifi-3c-squashfs-sysupgrade.bin OS1
   ```
