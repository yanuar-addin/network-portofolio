# Simulasi Celah Keamanan NAT Masquerade (Tanpa Out-Interface) di MikroTik – GNS3

Proyek lab jaringan untuk membuktikan bagaimana **NAT masquerade tanpa `Out. Interface`** dapat membuat firewall filter pada server internal **terlewati (bypass)**, serta cara memperbaikinya.

> **Tools:** GNS3 · MikroTik RouterOS (CHR) · VPCS · Winbox (GUI)
> **Topik:** Network Security · NAT · Firewall Filter · MikroTik

---

## Daftar Isi

1. [Ringkasan Proyek](#ringkasan-proyek)
2. [Topologi](#topologi)
3. [Tabel Parameter IP](#tabel-parameter-ip)
4. [Konfigurasi (Winbox)](#konfigurasi-winbox)
5. [Pengujian](#pengujian)
6. [Analisis](#analisis)
7. [Kesimpulan](#kesimpulan)
8. [Author](#author)

---

## Ringkasan Proyek

Pada skenario ini, **Router 2** berperan sebagai server internal yang dilindungi firewall: semua akses `input` dari luar subnet `172.31.10.0/24` di-*drop*.

Namun, jika **Router 1 (Gateway)** memakai aturan NAT masquerade **tanpa menentukan Out. Interface**, traffic dari client (`192.168.30.0/24`) menuju server ikut di-NAT menjadi `172.31.10.1`. Akibatnya, server mengira traffic berasal dari subnet lokalnya sendiri dan firewall pun **tidak memblokirnya**.

Proyek ini membuktikan celah tersebut, lalu memperbaikinya dengan mengisi `Out. Interface = ether1` (arah WAN/Internet).

---

## Topologi

```
                     +-----------------------+
                     |    GNS3 Cloud / NAT   |
                     +-----------+-----------+
                                 | (Internet)
                          [R1] ether1
                     +-----------+-----------+
                     |  Router 1 (Gateway)   |
                     |  IP LAN: 192.168.30.1 |
                     | IP Server:172.31.10.1 |
                     +----+-------------+----+
   [R1] ether2 (Client)   |             |   [R1] ether3 (Server Subnet)
                          |             |
     +--------------------+--+       +--+--------------------+
     |    VPCS 1 (Client)    |       | Router 2 (Internal GW)|
     | IP: 192.168.30.100/24 |       |  (Simulasi Server)    |
     | GW: 192.168.30.1      |       |  IP: 172.31.10.2/24   |
     +-----------------------+       +-----------------------+
```

**Screenshot topologi GNS3:**

<!-- Ganti path gambar di bawah dengan screenshot kamu -->
![Topologi GNS3](<img width="1920" height="1047" alt="image" src="https://github.com/user-attachments/assets/65929201-1f61-47e5-bdf5-e2ec63a0a448" />
)

---

## Tabel Parameter IP

| Perangkat | Interface | IP Address | Peran / Deskripsi |
|---|---|---|---|
| Router 1 (Gateway) | ether1 | Dynamic (DHCP) | Jalur Internet / WAN |
| Router 1 (Gateway) | ether2 | 192.168.30.1/24 | Gateway subnet LAN client |
| Router 1 (Gateway) | ether3 | 172.31.10.1/24 | Gateway subnet server lokal |
| Router 2 (Server) | ether1 | 172.31.10.2/24 | Server terproteksi firewall |
| VPCS 1 (Client) | Console | 192.168.30.100/24 | Client dari subnet lain |

---

## Konfigurasi (Winbox)

Seluruh konfigurasi router dilakukan melalui **Winbox GUI**.

### A. Router 1 (Gateway)

**1. Memberikan IP Address**

`IP → Addresses → +` lalu tambahkan:

- `192.168.30.1/24` pada interface `ether2` (Client)
- `172.31.10.1/24` pada interface `ether3` (Server)

**2. NAT Masquerade (konfigurasi rentan – Out. Interface kosong)**

`IP → Firewall → tab NAT → +`

- Tab **General**: Chain = `srcnat` (**Out. Interface dikosongkan**)
- Tab **Action**: Action = `masquerade`

**Screenshot konfigurasi Router 1:**

![Konfigurasi Router 1](images/02-konfigurasi-r1.png)

### B. Router 2 (Simulasi Server Terproteksi)

**1. Memberikan IP Address Server**

`IP → Addresses → +` lalu tambahkan `172.31.10.2/24` pada interface `ether1`.

**2. Memasang Firewall Filter Proteksi Server**

Server dikonfigurasi untuk memblokir (*drop*) semua akses `input` yang tidak berasal dari segmen lokalnya sendiri (`172.31.10.0/24`).

`IP → Firewall → tab Filter Rules → +`

- Tab **General**: Chain = `input`
- Tab **Advanced**: Src. Address = `!172.31.10.0/24` (artinya: selain IP segmen ini)
- Tab **Action**: Action = `drop`
- *(Opsional)* Centang **Log** dan isi Log Prefix = `BLOCKED-TRAFFIC` untuk melihat paket yang diblokir

**Screenshot konfigurasi Router 2:**

![Konfigurasi Router 2](images/03-konfigurasi-r2.png)

### C. Client (VPCS 1)

Buka console VPCS 1 di GNS3, lalu atur IP secara manual:

```
ip 192.168.30.100 255.255.255.0 192.168.30.1
```

**Screenshot konfigurasi client:**

![Konfigurasi VPCS](images/04-konfigurasi-vpcs.png)

---

## Pengujian

### Pengujian 1 – Membuktikan Celah (NAT tanpa Out. Interface)

Dari console VPCS 1 (`192.168.30.100`), ping ke IP server:

```
VPCS> ping 172.31.10.2
```

**Hasil:** Ping **REPLY (berhasil)** → firewall server berhasil ditembus.

**Penjelasan:** Karena Out. Interface pada NAT Router 1 dikosongkan, Router 1 meng-*masquerade* IP sumber VPCS (`192.168.30.100`) menjadi `172.31.10.1` saat menuju server. Firewall di Router 2 mengira traffic berasal dari IP lokalnya sendiri, sehingga aturan pemblokiran lolos.

**Screenshot hasil ping (celah terbukti):**

![Ping berhasil](images/05-ping-reply-celah.png)

### Pengujian 2 – Memperbaiki Konfigurasi NAT (Solusi Aman)

Di Winbox Router 1: `IP → Firewall → tab NAT`

1. Klik dua kali rule NAT masquerade.
2. Pada tab **General**, isi **Out. Interface = `ether1`** (interface ke arah ISP/Internet).
3. Klik **OK**.

**Screenshot perbaikan NAT:**

![Perbaikan NAT](images/06-perbaikan-nat.png)

Ulangi ping dari VPCS 1:

```
VPCS> ping 172.31.10.2
```

**Hasil:** **Request Timed Out** → traffic berhasil diblokir firewall server.

**Penjelasan:** Karena NAT hanya berlaku untuk `ether1` (WAN), paket dari VPCS menuju server tetap membawa IP aslinya (`192.168.30.100`). Firewall Filter di Router 2 mendeteksi IP dari luar subnet lokal dan berhasil memblokirnya.

**Screenshot hasil ping (setelah perbaikan):**

![Ping timeout](images/07-ping-timeout-aman.png)

**Screenshot log firewall di Router 2 (`BLOCKED-TRAFFIC`, opsional):**

![Log firewall](images/08-log-firewall-blocked.png)

---

## Analisis

| Kondisi | Out. Interface NAT | Source IP yang dilihat Server | Hasil |
|---|---|---|---|
| Rentan | Kosong | `172.31.10.1` (hasil masquerade R1) | Lolos firewall → **Ping REPLY** |
| Aman | `ether1` | `192.168.30.100` (IP asli client) | Diblokir → **Request Timed Out** |

---

## Kesimpulan

1. NAT masquerade tanpa Out. Interface adalah **miskonfigurasi umum** yang dapat melemahkan firewall di belakangnya.
2. Selalu batasi aturan masquerade pada interface WAN.
3. Firewall berbasis source address tidak boleh diandalkan sendirian; kombinasikan dengan segmentasi (misalnya aturan `forward`) dan prinsip *least privilege*.

---

## Author

**M. Yanuar Imam Addin**
Teknik Informatika · Network Engineering

<!-- Tambahkan link GitHub / LinkedIn kamu di sini -->

---

## Struktur Repository (Disarankan)

```
.
├── README.md
└── images/
    ├── 01-topologi-gns3.png
    ├── 02-konfigurasi-r1.png
    ├── 03-konfigurasi-r2.png
    ├── 04-konfigurasi-vpcs.png
    ├── 05-ping-reply-celah.png
    ├── 06-perbaikan-nat.png
    ├── 07-ping-timeout-aman.png
    └── 08-log-firewall-blocked.png
```
