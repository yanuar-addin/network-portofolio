# 🌐 VLAN Segmentation dengan MikroTik CHR di GNS3

Projek lab jaringan yang mensimulasikan **segmentasi VLAN** menggunakan 2 router **MikroTik CHR (RouterOS 7.24.7)** di **GNS3**. Router 1 berperan sebagai **Gateway** (inter-VLAN routing, DHCP Server, NAT), sedangkan Router 2 berperan sebagai **Switch Distribusi** dengan metode **Bridge VLAN Filtering**.

![MikroTik](https://img.shields.io/badge/MikroTik-RouterOS%207.24.7-blue)
![GNS3](https://img.shields.io/badge/GNS3-2.2.63-green)
![Topic](https://img.shields.io/badge/Topic-VLAN%20%7C%20DHCP%20%7C%20NAT-orange)

---

## 📑 Daftar Isi

1. [Tujuan Projek](#-tujuan-projek)
2. [Tools & Lingkungan](#-tools--lingkungan)
3. [Topologi](#-topologi)
4. [Tabel Parameter](#-tabel-parameter)
5. [Konfigurasi Router 1 (Gateway)](#-konfigurasi-router-1-gateway)
6. [Konfigurasi Router 2 (Switch)](#-konfigurasi-router-2-switch-distribusi)
7. [Pengujian](#-pengujian)
8. [Troubleshooting](#-troubleshooting)
9. [Hasil Pembelajaran](#-hasil-pembelajaran)
10. [Author](#-author)

---

## 🎯 Tujuan Projek

- Memahami konsep **VLAN**, **trunk port**, dan **access port**.
- Mengimplementasikan **Bridge VLAN Filtering** pada MikroTik CHR (CHR tidak memiliki *hardware switch chip*).
- Membuat **inter-VLAN routing** menggunakan *router-on-a-stick*.
- Mengatur **DHCP Server** per VLAN dan **NAT masquerade** agar semua VLAN dapat mengakses internet.
- Memisahkan jaringan **Staff (VLAN 10)** dan **Guest (VLAN 20)**.

---

## 🛠 Tools & Lingkungan

| Komponen | Keterangan |
|---|---|
| Emulator | GNS3 2.2.63 |
| OS Host | Linux (64-bit) |
| Router | 2× MikroTik CHR RouterOS 7.24.7 |
| Client | 2× VPCS (PC1 & PC2) |
| Internet | NAT1 (GNS3) |
| Tool konfigurasi | Winbox / Terminal RouterOS |

---

## 🗺 Topologi

### Screenshot Topologi GNS3

![Topologi GNS3](images/01-topologi-gns3.png)

### Diagram Logis

```text
                     +-----------------------+
                     |    GNS3 Cloud / NAT   |
                     +-----------+-----------+
                                 | (Internet)
                          [R1] ether1
                     +-----------+-----------+
                     |  Router 1 (Gateway)   |
                     |                       |
                     |  ether4 (Trunk Port)  |
                     +-----------+-----------+
                                 |
                          Kabel Trunk (VLAN 10 & 20)
                                 |
                     +-----------+-----------+
                     |  ether1 (Trunk Port)  |
                     |                       |
                     | Router 2 (Switch CHR) |
                     | (Bridge VLAN Filter)  |
                     +----+-------------+----+
                          |             |
        [ether2: Access]                 [ether3: Access]
         (VLAN ID: 10)                    (VLAN ID: 20)
               |                                |
     +---------+---------+            +---------+---------+
     |  VPCS 1 (Staff)   |            |  VPCS 2 (Guest)   |
     | IP: 172.16.10.x   |            | IP: 172.16.20.x   |
     +-------------------+            +-------------------+
```

---

## 📋 Tabel Parameter

| Perangkat | Interface / Port | Peran Port | VLAN ID | Subnet / IP Gateway |
|---|---|---|---|---|
| **Router 1 (GW)** | `ether1` | WAN / Internet | - | Dynamic (DHCP Client + NAT) |
| **Router 1 (GW)** | `ether4` | **Trunk** (ke R2 `ether1`) | 10, 20 | Parent Interface VLAN |
| **Router 1 (GW)** | `vlan10-Staff` | Gateway VLAN 10 | 10 | `172.16.10.1/24` |
| **Router 1 (GW)** | `vlan20-Guest` | Gateway VLAN 20 | 20 | `172.16.20.1/24` |
| **Router 2 (Switch)** | `ether1` | **Trunk** (dari R1 `ether4`) | 10, 20 | Tagged Port |
| **Router 2 (Switch)** | `ether2` | **Access** (ke PC1) | 10 | Untagged / PVID 10 |
| **Router 2 (Switch)** | `ether3` | **Access** (ke PC2) | 20 | Untagged / PVID 20 |

---

## ⚙️ Konfigurasi Router 1 (Gateway)

### 1. Membuat Interface VLAN di bawah `ether4`

**Winbox:** `Interfaces` → `+` → `VLAN`

| Name | VLAN ID | Interface |
|---|---|---|
| `vlan10-Staff` | 10 | `ether4` |
| `vlan20-Guest` | 20 | `ether4` |

📸 **Screenshot:**

![R1 - Interface VLAN](images/02-r1-interface-vlan.png)

### 2. Memberi IP Address pada Masing-masing VLAN

**Winbox:** `IP` → `Addresses` → `+`

| Address | Interface |
|---|---|
| `172.16.10.1/24` | `vlan10-Staff` |
| `172.16.20.1/24` | `vlan20-Guest` |

📸 **Screenshot:**

![R1 - IP Address](images/03-r1-ip-address.png)

### 3. DHCP Server per VLAN

**Winbox:** `IP` → `DHCP Server` → `DHCP Setup`

- Jalankan **DHCP Setup** untuk interface `vlan10-Staff`, klik **Next** sampai selesai.
- Ulangi untuk interface `vlan20-Guest`.

📸 **Screenshot:**

![R1 - DHCP Server](images/04-r1-dhcp-server.png)

### 4. Koneksi Internet (DHCP Client) & NAT

**DHCP Client:** `IP` → `DHCP Client` → `+` → Interface: `ether1`

**NAT:** `IP` → `Firewall` → tab `NAT` → `+`
- General: Chain `srcnat`, Out. Interface `ether1`
- Action: `masquerade`

📸 **Screenshot:**

![R1 - DHCP Client & NAT](images/05-r1-dhcp-client-nat.png)

### 💻 Versi CLI (Terminal RouterOS) — Router 1

```routeros
# Interface VLAN
/interface vlan
add name=vlan10-Staff vlan-id=10 interface=ether4
add name=vlan20-Guest vlan-id=20 interface=ether4

# IP Address
/ip address
add address=172.16.10.1/24 interface=vlan10-Staff
add address=172.16.20.1/24 interface=vlan20-Guest

# DHCP Server
/ip pool
add name=pool-staff ranges=172.16.10.10-172.16.10.254
add name=pool-guest ranges=172.16.20.10-172.16.20.254

/ip dhcp-server
add name=dhcp-staff interface=vlan10-Staff address-pool=pool-staff disabled=no
add name=dhcp-guest interface=vlan20-Guest address-pool=pool-guest disabled=no

/ip dhcp-server network
add address=172.16.10.0/24 gateway=172.16.10.1 dns-server=8.8.8.8
add address=172.16.20.0/24 gateway=172.16.20.1 dns-server=8.8.8.8

# WAN & NAT
/ip dhcp-client add interface=ether1 disabled=no
/ip firewall nat add chain=srcnat out-interface=ether1 action=masquerade
```

---

## ⚙️ Konfigurasi Router 2 (Switch Distribusi)

Di Router 2, port `ether1`, `ether2`, dan `ether3` dikelompokkan ke dalam satu **Bridge**, lalu **VLAN Filtering** diaktifkan.

### 1. Membuat Bridge Utama

**Winbox:** `Bridge` → tab `Bridge` → `+` → Name: `bridge-vlan`

📸 **Screenshot:**

![R2 - Bridge](images/06-r2-bridge.png)

### 2. Memasukkan Port ke Bridge & Mengatur PVID

**Winbox:** `Bridge` → tab `Ports` → `+`

| Interface | Bridge | PVID | Peran |
|---|---|---|---|
| `ether1` | `bridge-vlan` | 1 (default) | Trunk |
| `ether2` | `bridge-vlan` | 10 | Access VLAN 10 |
| `ether3` | `bridge-vlan` | 20 | Access VLAN 20 |

📸 **Screenshot:**

![R2 - Bridge Ports](images/07-r2-bridge-ports.png)

### 3. Memetakan Tagged (Trunk) dan Untagged (Access)

**Winbox:** `Bridge` → tab `VLANs` → `+`

| VLAN IDs | Tagged | Untagged |
|---|---|---|
| 10 | `ether1` | `ether2` |
| 20 | `ether1` | `ether3` |

📸 **Screenshot:**

![R2 - Bridge VLANs](images/08-r2-bridge-vlans.png)

### 4. Mengaktifkan VLAN Filtering

**Winbox:** `Bridge` → klik 2× `bridge-vlan` → tab `VLAN` → centang **VLAN Filtering** → `Apply` → `OK`

> ⚠️ Aktifkan VLAN Filtering **paling akhir**, setelah semua port dan tabel VLAN selesai dikonfigurasi, agar tidak terputus dari router saat konfigurasi.

📸 **Screenshot:**

![R2 - VLAN Filtering](images/09-r2-vlan-filtering.png)

### 💻 Versi CLI (Terminal RouterOS) — Router 2

```routeros
# Bridge
/interface bridge add name=bridge-vlan

# Port bridge + PVID
/interface bridge port
add bridge=bridge-vlan interface=ether1
add bridge=bridge-vlan interface=ether2 pvid=10
add bridge=bridge-vlan interface=ether3 pvid=20

# Tabel VLAN
/interface bridge vlan
add bridge=bridge-vlan vlan-ids=10 tagged=ether1 untagged=ether2
add bridge=bridge-vlan vlan-ids=20 tagged=ether1 untagged=ether3

# Aktifkan VLAN Filtering (terakhir)
/interface bridge set bridge-vlan vlan-filtering=yes
```

---

## ✅ Pengujian

### 1. PC1 (VLAN 10 – Staff)

```text
PC1> ip dhcp
```

Hasil yang diharapkan: mendapat IP dalam subnet `172.16.10.x`.

📸 **Screenshot:**

![Test - PC1 DHCP](images/10-test-pc1-dhcp.png)

### 2. PC2 (VLAN 20 – Guest)

```text
PC2> ip dhcp
```

Hasil yang diharapkan: mendapat IP dalam subnet `172.16.20.x`.

📸 **Screenshot:**

![Test - PC2 DHCP](images/11-test-pc2-dhcp.png)

### 3. Uji Konektivitas

```text
PC1> ping 172.16.10.1      # gateway VLAN 10
PC1> ping 172.16.20.1      # gateway VLAN 20 (inter-VLAN routing)
PC1> ping 8.8.8.8          # internet
```

📸 **Screenshot:**

![Test - Ping](images/12-test-ping.png)

### 4. Verifikasi di Router

```routeros
/ip dhcp-server lease print
/interface bridge vlan print
/interface bridge port print
```

📸 **Screenshot:**

![Verifikasi - DHCP Lease](images/13-verifikasi-dhcp-lease.png)

---

## 🔧 Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| PC tidak mendapat IP | PVID salah / VLAN Filtering belum aktif | Cek `/interface bridge port print` dan pastikan PVID sesuai |
| Ping antar VLAN gagal | IP gateway belum terpasang di interface VLAN R1 | Cek `/ip address print` di Router 1 |
| Tidak ada internet | NAT belum dibuat / DHCP Client `ether1` belum bound | Cek `/ip firewall nat print` dan `/ip dhcp-client print` |
| Console GNS3: *"destination port is not free"* | Port router sudah terpakai oleh kabel lain | Hapus link lama atau pilih port lain yang masih kosong |

---

## 📚 Hasil Pembelajaran

- Perbedaan **access port** (untagged/PVID) dan **trunk port** (tagged).
- Cara kerja **Bridge VLAN Filtering** di RouterOS 7.
- Konsep **router-on-a-stick** untuk routing antar VLAN.
- Konfigurasi **DHCP Server multi-subnet** dan **NAT masquerade**.
- Dasar troubleshooting jaringan lewat verifikasi per-layer.

---

## 📁 Struktur Repository

```text
.
├── README.md
└── images/
    ├── 01-topologi-gns3.png
    ├── 02-r1-interface-vlan.png
    ├── 03-r1-ip-address.png
    ├── 04-r1-dhcp-server.png
    ├── 05-r1-dhcp-client-nat.png
    ├── 06-r2-bridge.png
    ├── 07-r2-bridge-ports.png
    ├── 08-r2-bridge-vlans.png
    ├── 09-r2-vlan-filtering.png
    ├── 10-test-pc1-dhcp.png
    ├── 11-test-pc2-dhcp.png
    ├── 12-test-ping.png
    └── 13-verifikasi-dhcp-lease.png
```

---

## 👤 Author

**M. Yanuar Imam Addin**
Fresh graduate Teknik Informatika | Fokus: IT Network (MikroTik)

🔗 GitHub: [@yanuar-addin](https://github.com/yanuar-addin)
