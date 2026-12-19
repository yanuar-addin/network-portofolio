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

<p align="center">
  <img src="https://github.com/user-attachments/assets/65929201-1f61-47e5-bdf5-e2ec63a0a448" alt="Topologi GNS3" width="800"><br>
  <em>Gambar 1. Topologi proyek di GNS3</em>
</p>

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

<p align="center">
  <img src="https://github.com/user-attachments/assets/94febeda-67da-4ab2-ac10-1884d97d91f7" alt="IP Address Router 1" width="500"><br>
  <em>Gambar 2. Konfigurasi IP Address pada Router 1</em>
</p>

**2. NAT Masquerade (konfigurasi rentan – Out. Interface kosong)**

`IP → Firewall → tab NAT → +`

- Tab **General**: Chain = `srcnat` (**Out. Interface dikosongkan**)
- Tab **Action**: Action = `masquerade`

<p align="center">
  <img src="https://github.com/user-attachments/assets/d8071aed-97ef-43a9-8777-0b7d303c933d" alt="NAT Masquerade tab General" width="500"><br>
  <em>Gambar 3. Rule NAT masquerade, Out. Interface dikosongkan</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c09c9e63-9c36-48b9-9c27-17b79220556d" alt="Daftar rule NAT" width="650"><br>
  <em>Gambar 4. Daftar rule NAT pada Router 1</em>
</p>

### B. Router 2 (Simulasi Server Terproteksi)

**1. Memberikan IP Address Server**

`IP → Addresses → +` lalu tambahkan `172.31.10.2/24` pada interface `ether1`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1e4d27a1-7379-41ca-9ba8-81ed1a35316c" alt="IP Address Router 2" width="500"><br>
  <em>Gambar 5. Konfigurasi IP Address pada Router 2</em>
</p>

**2. Memasang Firewall Filter Proteksi Server**

Server dikonfigurasi untuk memblokir (*drop*) semua akses `input` yang tidak berasal dari segmen lokalnya sendiri (`172.31.10.0/24`).

`IP → Firewall → tab Filter Rules → +`

- Tab **General**: Chain = `input`
- Tab **General**: Src. Address = `!172.31.10.0/24` (artinya: selain IP segmen ini)
- Tab **Action**: Action = `drop`

<p align="center">
  <img src="https://github.com/user-attachments/assets/bc53ce67-d951-404f-81fc-70055057ea4e" alt="Filter Rule tab General" width="500"><br>
  <em>Gambar 6. Rule filter input, Src. Address = !172.31.10.0/24</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/63c6916a-4d1e-4b3e-878c-8e01a900c9e5" alt="Daftar filter rule" width="650"><br>
  <em>Gambar 7. Daftar filter rule pada Router 2</em>
</p>

### C. Client (VPCS 1)

Buka console VPCS 1 di GNS3, lalu atur IP secara manual:

```
ip 192.168.30.100 255.255.255.0 192.168.30.1
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/9602cb9f-aa5c-43ec-a9fb-21e94144d5ae" alt="Konfigurasi VPCS" width="650"><br>
  <em>Gambar 8. Konfigurasi IP pada VPCS 1</em>
</p>

---

## Pengujian

### Pengujian 1 – Membuktikan Celah (NAT tanpa Out. Interface)

Dari console VPCS 1 (`192.168.30.100`), ping ke IP server:

```
VPCS> ping 172.31.10.2
```

**Hasil:** Ping **REPLY (berhasil)** → firewall server berhasil ditembus.

**Penjelasan:** Karena Out. Interface pada NAT Router 1 dikosongkan, Router 1 meng-*masquerade* IP sumber VPCS (`192.168.30.100`) menjadi `172.31.10.1` saat menuju server. Firewall di Router 2 mengira traffic berasal dari IP lokalnya sendiri, sehingga aturan pemblokiran lolos.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d01fc1bf-b02b-4f74-a1a0-7f58cb4344e1" alt="Ping berhasil" width="650"><br>
  <em>Gambar 9. Ping REPLY, celah keamanan terbukti</em>
</p>

### Pengujian 2 – Memperbaiki Konfigurasi NAT (Solusi Aman)

Di Winbox Router 1: `IP → Firewall → tab NAT`

1. Klik dua kali rule NAT masquerade.
2. Pada tab **General**, isi **Out. Interface = `ether1`** (interface ke arah ISP/Internet).
3. Klik **OK**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5297cb3f-7e80-4a0f-8eb7-af0ebc0715cb" alt="NAT dengan Out. Interface ether1" width="500"><br>
  <em>Gambar 10. Rule NAT dengan Out. Interface = ether1</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/95ab9d17-8536-4bd4-bc73-9da11a3af36e" alt="Daftar NAT setelah perbaikan" width="650"><br>
  <em>Gambar 11. Daftar rule NAT setelah diperbaiki</em>
</p>

Ulangi ping dari VPCS 1:

```
VPCS> ping 172.31.10.2
```

**Hasil:** **Request Timed Out** → traffic berhasil diblokir firewall server.

**Penjelasan:** Karena NAT hanya berlaku untuk `ether1` (WAN), paket dari VPCS menuju server tetap membawa IP aslinya (`192.168.30.100`). Firewall Filter di Router 2 mendeteksi IP dari luar subnet lokal dan berhasil memblokirnya.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2cfa1ec6-311c-4813-af52-6a33e5967e7f" alt="Ping timeout" width="650"><br>
  <em>Gambar 12. Ping Request Timed Out, server aman</em>
</p>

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
