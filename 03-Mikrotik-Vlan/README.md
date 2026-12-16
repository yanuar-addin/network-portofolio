# VLAN Segmentation dengan MikroTik CHR di GNS3

Projek lab jaringan yang mensimulasikan **segmentasi VLAN** menggunakan 2 router **MikroTik CHR (RouterOS 7.24.7)** di **GNS3**. Router 1 berperan sebagai **Gateway** (inter-VLAN routing, DHCP Server, NAT), sedangkan Router 2 berperan sebagai **Switch Distribusi** dengan metode **Bridge VLAN Filtering**.

![MikroTik](https://img.shields.io/badge/MikroTik-RouterOS%207.24.7-blue)
![GNS3](https://img.shields.io/badge/GNS3-2.2.63-green)
![Topic](https://img.shields.io/badge/Topic-VLAN%20%7C%20DHCP%20%7C%20NAT-orange)

---

## Daftar Isi

1. [Tujuan Projek](#tujuan-projek)
2. [Tools & Lingkungan](#tools--lingkungan)
3. [Topologi](#topologi)
4. [Tabel Parameter](#tabel-parameter)
5. [Konfigurasi Router 1 (Gateway)](#konfigurasi-router-1-gateway)
6. [Konfigurasi Router 2 (Switch Distribusi)](#konfigurasi-router-2-switch-distribusi)
7. [Pengujian](#pengujian)
8. [Troubleshooting](#troubleshooting)
9. [Hasil Pembelajaran](#hasil-pembelajaran)
10. [Author](#author)

---

## Tujuan Projek

- Memahami konsep **VLAN**, **trunk port**, dan **access port**.
- Mengimplementasikan **Bridge VLAN Filtering** pada MikroTik CHR (CHR tidak memiliki *hardware switch chip*).
- Membuat **inter-VLAN routing** menggunakan *router-on-a-stick*.
- Mengatur **DHCP Server** per VLAN dan **NAT masquerade** agar semua VLAN dapat mengakses internet.
- Memisahkan jaringan menjadi **VLAN 10** dan **VLAN 20**.

---

## Tools & Lingkungan

| Komponen | Keterangan |
|---|---|
| Emulator | GNS3 2.2.63 |
| OS Host | Linux (64-bit) |
| Router | 2× MikroTik CHR RouterOS 7.24.7 |
| Client | 2× VPCS (PC1 & PC2) |
| Internet | NAT1 (GNS3) |
| Tool konfigurasi | Winbox / Terminal RouterOS |

---

## Topologi

### Screenshot Topologi GNS3

<!-- Paste screenshot topologi GNS3 di bawah ini -->
<img width="1920" height="1047" alt="image" src="https://github.com/user-attachments/assets/dba14fe8-f233-4294-bb38-2fc098e6df80" />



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
     |  VPCS 1 (PC1)     |            |  VPCS 2 (PC2)     |
     | IP: 172.16.10.x   |            | IP: 172.16.20.x   |
     +-------------------+            +-------------------+
```

---

## Tabel Parameter

| Perangkat | Interface / Port | Peran Port | VLAN ID | Subnet / IP Gateway |
|---|---|---|---|---|
| **Router 1 (GW)** | `ether1` | WAN / Internet | - | Dynamic (DHCP Client + NAT) |
| **Router 1 (GW)** | `ether4` | **Trunk** (ke R2 `ether1`) | 10, 20 | Parent Interface VLAN |
| **Router 1 (GW)** | `vlan10` | Gateway VLAN 10 | 10 | `172.16.10.1/24` |
| **Router 1 (GW)** | `vlan20` | Gateway VLAN 20 | 20 | `172.16.20.1/24` |
| **Router 2 (Switch)** | `ether1` | **Trunk** (dari R1 `ether4`) | 10, 20 | Tagged Port |
| **Router 2 (Switch)** | `ether2` | **Access** (ke PC1) | 10 | Untagged / PVID 10 |
| **Router 2 (Switch)** | `ether3` | **Access** (ke PC2) | 20 | Untagged / PVID 20 |

---

## Konfigurasi Router 1 (Gateway)

### 1. Membuat Interface VLAN di bawah `ether4`

**Winbox:** `Interfaces` → `+` → `VLAN`

| Name | VLAN ID | Interface |
|---|---|---|
| `vlan10` | 10 | `ether4` |
| `vlan20` | 20 | `ether4` |

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="1773" height="251" alt="image" src="https://github.com/user-attachments/assets/c0d7ecdb-9b45-4052-814d-14986d25815d" />



### 2. Memberi IP Address pada Masing-masing VLAN

**Winbox:** `IP` → `Addresses` → `+`

| Address | Interface |
|---|---|
| `172.16.10.1/24` | `vlan10` |
| `172.16.20.1/24` | `vlan20` |

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="606" height="159" alt="image" src="https://github.com/user-attachments/assets/60d25207-be77-4243-ba79-405af13c3aa5" />



### 3. DHCP Server per VLAN

**Winbox:** `IP` → `DHCP Server` → `DHCP Setup`

- Jalankan **DHCP Setup** untuk interface `vlan10`, klik **Next** sampai selesai.
- Ulangi untuk interface `vlan20`.

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="906" height="161" alt="image" src="https://github.com/user-attachments/assets/a91522f5-37c5-4828-be99-ef03622f9f21" />



### 4. Koneksi Internet (DHCP Client) & NAT

**DHCP Client:** `IP` → `DHCP Client` → `+` → Interface: `ether1`

**NAT:** `IP` → `Firewall` → tab `NAT` → `+`
- General: Chain `srcnat`, Out. Interface `ether1`
- Action: `masquerade`

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="884" height="165" alt="image" src="https://github.com/user-attachments/assets/731823cf-7cae-4a63-9866-80536fa67b06" />
<img width="1523" height="168" alt="image" src="https://github.com/user-attachments/assets/7e49b774-ba8f-41ea-8f99-a21bcebd77bb" />




### Versi CLI (Terminal RouterOS) — Router 1

```routeros
# Interface VLAN
/interface vlan
add name=vlan10 vlan-id=10 interface=ether4
add name=vlan20 vlan-id=20 interface=ether4

# IP Address
/ip address
add address=172.16.10.1/24 interface=vlan10
add address=172.16.20.1/24 interface=vlan20

# DHCP Server
/ip pool
add name=pool-vlan10 ranges=172.16.10.10-172.16.10.254
add name=pool-vlan20 ranges=172.16.20.10-172.16.20.254

/ip dhcp-server
add name=dhcp-vlan10 interface=vlan10 address-pool=pool-vlan10 disabled=no
add name=dhcp-vlan20 interface=vlan20 address-pool=pool-vlan20 disabled=no

/ip dhcp-server network
add address=172.16.10.0/24 gateway=172.16.10.1 dns-server=8.8.8.8
add address=172.16.20.0/24 gateway=172.16.20.1 dns-server=8.8.8.8

# WAN & NAT
/ip dhcp-client add interface=ether1 disabled=no
/ip firewall nat add chain=srcnat out-interface=ether1 action=masquerade
```

---

## Konfigurasi Router 2 (Switch Distribusi)

Di Router 2, port `ether1`, `ether2`, dan `ether3` dikelompokkan ke dalam satu **Bridge**, lalu **VLAN Filtering** diaktifkan.

### 1. Membuat Bridge Utama

**Winbox:** `Bridge` → tab `Bridge` → `+` → Name: `bridge-vlan`

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="1776" height="134" alt="image" src="https://github.com/user-attachments/assets/7b6facc4-65c5-43d7-acc7-16bbb58d0097" />



### 2. Memasukkan Port ke Bridge & Mengatur PVID

**Winbox:** `Bridge` → tab `Ports` → `+`

| Interface | Bridge | PVID | Peran |
|---|---|---|---|
| `ether1` | `bridge-vlan` | 1 (default) | Trunk |
| `ether2` | `bridge-vlan` | 10 | Access VLAN 10 |
| `ether3` | `bridge-vlan` | 20 | Access VLAN 20 |

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="1774" height="232" alt="image" src="https://github.com/user-attachments/assets/7c0029db-63a9-49c6-a1cc-38ea9b2ff342" />



### 3. Memetakan Tagged (Trunk) dan Untagged (Access)

**Winbox:** `Bridge` → tab `VLANs` → `+`

| VLAN IDs | Tagged | Untagged |
|---|---|---|
| 10 | `ether1` | `ether2` |
| 20 | `ether1` | `ether3` |

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="1774" height="222" alt="image" src="https://github.com/user-attachments/assets/22fd6958-08f6-40d3-9487-6002954aa26b" />



### 4. Mengaktifkan VLAN Filtering

**Winbox:** `Bridge` → klik 2× `bridge-vlan` → tab `VLAN` → centang **VLAN Filtering** → `Apply` → `OK`

> ⚠️ Aktifkan VLAN Filtering **paling akhir**, setelah semua port dan tabel VLAN selesai dikonfigurasi, agar tidak terputus dari router saat konfigurasi.

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="750" height="310" alt="image" src="https://github.com/user-attachments/assets/cfcdaf42-8b08-4b21-8bef-d01d1f9323d5" />


### Versi CLI (Terminal RouterOS) — Router 2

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

## Pengujian

### 1. PC1 (VLAN 10)

```text
PC1> ip dhcp
```

Hasil yang diharapkan: mendapat IP dalam subnet `172.16.10.x`.

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="664" height="510" alt="image" src="https://github.com/user-attachments/assets/cdb125bd-46eb-4b93-8f5b-5c0fca96c80f" />



### 2. PC2 (VLAN 20)

```text
PC2> ip dhcp
```

Hasil yang diharapkan: mendapat IP dalam subnet `172.16.20.x`.

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="654" height="508" alt="image" src="https://github.com/user-attachments/assets/1cf71200-e7b0-4dbb-b6b7-dbc6f795d84e" />



### 3. Uji Konektivitas

```text
PC1> ping goole.com      
PC2> ping goole.com                
```

📸 **Screenshot:**

<!-- Paste screenshot di sini -->
<img width="662" height="512" alt="image" src="https://github.com/user-attachments/assets/0e61c2d5-5b47-44dc-a057-11131ace4fdb" />
<img width="667" height="522" alt="image" src="https://github.com/user-attachments/assets/0325da53-f1f2-4db8-b455-09e173111fce" />







---

## Troubleshooting

| Masalah | Kemungkinan Penyebab | Solusi |
|---|---|---|
| PC tidak mendapat IP | PVID salah / VLAN Filtering belum aktif | Cek `/interface bridge port print` dan pastikan PVID sesuai |
| Ping antar VLAN gagal | IP gateway belum terpasang di interface VLAN R1 | Cek `/ip address print` di Router 1 |
| Tidak ada internet | NAT belum dibuat / DHCP Client `ether1` belum bound | Cek `/ip firewall nat print` dan `/ip dhcp-client print` |
| Console GNS3: *"destination port is not free"* | Port router sudah terpakai oleh kabel lain | Hapus link lama atau pilih port lain yang masih kosong |

---

## Hasil Pembelajaran

- Perbedaan **access port** (untagged/PVID) dan **trunk port** (tagged).
- Cara kerja **Bridge VLAN Filtering** di RouterOS 7.
- Konsep **router-on-a-stick** untuk routing antar VLAN.
- Konfigurasi **DHCP Server multi-subnet** dan **NAT masquerade**.
- Dasar troubleshooting jaringan lewat verifikasi per-layer.

---

## Author

**M. Yanuar Imam Addin**
Fresh graduate Teknik Informatika | Fokus: IT Network (MikroTik)

🔗 GitHub: [@yanuar-addin](https://github.com/yanuar-addin)
