# 🌐 Network Engineering Portofolio

Kumpulan proyek simulasi dan implementasi jaringan komputer yang saya kerjakan menggunakan **Cisco Packet Tracer**, **GNS3**, dan **MikroTik RouterOS**. Setiap proyek dilengkapi dokumentasi langkah konfigurasi, topologi, dan hasil pengujian.

---

## 📚 Daftar Proyek

| No | Proyek | Deskripsi | Tools |
| :-: | :--- | :--- | :--- |
| 1 | [Simulasi Topologi Jaringan Perkantoran Multi-Divisi](./01-jaringan-multi-divisi) | Perancangan jaringan LAN 3 divisi (IT, HR, Finance) dengan penerapan subnetting `/26` dan routing antar-subnetwork. | Cisco Packet Tracer |
| 2 | [Implementasi MikroTik Hotspot & Sistem WiFi Voucheran](./02-mikrotik-hotspot-voucher) | Router gateway WiFi voucheran skala pemula: DHCP, NAT, Hotspot Server, dan billing voucher dengan Mikhmon. File konfigurasi `.rsc` tersedia. | GNS3, MikroTik CHR, Winbox, Mikhmon |
| 3 | [VLAN Segmentation dengan MikroTik CHR (Bridge VLAN Filtering)](./03-Mikrotik-Vlan) | Segmentasi jaringan menjadi VLAN 10 dan VLAN 20 dengan 2 router: Router 1 sebagai gateway (inter-VLAN routing, DHCP Server per VLAN, NAT) dan Router 2 sebagai switch distribusi dengan Bridge VLAN Filtering. | GNS3, MikroTik CHR, Winbox, VPCS |
| 4 | [Simulasi Celah Keamanan NAT Masquerade & Firewall Filter MikroTik](./04-Mikrotik-Firewall-NAT) | Membuktikan bahwa NAT masquerade tanpa `Out. Interface` dapat membuat firewall filter server internal terlewati (bypass), lalu memperbaikinya dengan membatasi masquerade ke interface WAN (`ether1`). | GNS3, MikroTik CHR, Winbox, VPCS |

---

## 🧰 Keahlian yang Dipraktikkan

- **Dasar jaringan**: subnetting (VLSM/CIDR), routing antar-subnet, DHCP, DNS, NAT
- **MikroTik RouterOS**: bridge, DHCP client/server, firewall NAT, firewall filter, Hotspot, manajemen user dan hak akses
- **Keamanan jaringan**: analisis miskonfigurasi NAT masquerade, proteksi server dengan firewall filter (chain `input`), pengujian bypass dan verifikasi perbaikan
- **VLAN & switching**: VLAN trunk/access port, Bridge VLAN Filtering, inter-VLAN routing (router-on-a-stick)
- **Simulasi & dokumentasi**: topologi virtual di GNS3 dan Packet Tracer, dokumentasi teknis berbasis Markdown
- **Billing hotspot**: integrasi Mikhmon (user profile, generate, dan cetak voucher)

---

## 📬 Kontak

- GitHub: [@yanuar-addin](https://github.com/yanuar-addin)
