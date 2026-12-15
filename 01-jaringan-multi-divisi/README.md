# Simulasi Topologi Jaringan Perkantoran Multi-Divisi

Proyek portofolio jaringan komputer menggunakan **Cisco Packet Tracer** untuk merancang LAN skala perkantoran yang tersegmentasi ke dalam tiga divisi (IT, HR, Finance). Proyek ini menerapkan **subnetting** dan **routing antar-subnet** melalui satu router yang menghubungkan tiap divisi lewat antarmuka fisiknya sendiri.

---

## 📐 Skema Topologi Jaringan

<p align="center">
  <img src="https://github.com/user-attachments/assets/dbd85ca7-248e-4848-b5d2-3e6b6646984f" alt="Topologi Jaringan Keseluruhan" width="850">
  <br>
  <em>(Keterangan: 1 router Cisco 2911, 3 switch Cisco 2960-24TT, dan 25 PC yang terbagi ke Divisi IT, HR, dan Finance. Tiap switch terhubung ke satu port GigabitEthernet pada router.)</em>
</p>

| Komponen | Jumlah | Keterangan |
| :--- | :---: | :--- |
| Router Cisco 2911 | 1 | Default gateway ketiga divisi |
| Switch Cisco 2960-24TT | 3 | Satu switch per divisi |
| PC | 25 | IT: 5 unit, HR: 10 unit, Finance: 10 unit |

---

## 📋 Perancangan Subnetting

Proyek ini menggunakan blok alamat privat (RFC 1918) **`192.168.1.0/24`** (256 alamat). Blok tersebut dipecah menjadi subnet berukuran **`/26`** (`255.255.255.192`), masing-masing berisi 64 alamat (62 host usable).

**Perhitungan:**
- Prefix `/26` berarti 6 bit host, sehingga jumlah alamat = 2⁶ = **64**
- Host usable = 64 − 2 (network ID dan broadcast) = **62**
- Block size = 256 − 192 = **64**, sehingga subnet berikutnya dimulai di kelipatan 64 (`.0`, `.64`, `.128`, `.192`)

### Alokasi per Divisi

| Divisi | Network ID | Host Usable | Broadcast | Default Gateway | Port Router | PC Terpasang |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **IT** | `192.168.1.0/26` | `.1` – `.62` | `192.168.1.63` | `192.168.1.1` | Gi0/0 | `.2` – `.6` (5 PC) |
| **HR** | `192.168.1.64/26` | `.65` – `.126` | `192.168.1.127` | `192.168.1.65` | Gi0/1 | `.66` – `.75` (10 PC) |
| **Finance** | `192.168.1.128/26` | `.129` – `.190` | `192.168.1.191` | `192.168.1.129` | Gi0/2 | `.130` – `.139` (10 PC) |
| *(Cadangan)* | `192.168.1.192/26` | `.193` – `.254` | `192.168.1.255` | – | – | Belum dipakai |

> Alamat pertama pada tiap subnet (`.1`, `.65`, `.129`) dipakai sebagai gateway di router, sedangkan PC mulai dari alamat berikutnya. Subnet `192.168.1.192/26` sengaja dibiarkan kosong sebagai cadangan untuk divisi baru.

### Catatan Desain

- Subnet `/26` dipilih agar setiap divisi punya ruang pertumbuhan yang longgar (62 host per divisi, sedangkan saat ini terpasang 5–10 PC).
- Jika ingin alokasi yang lebih hemat, topologi ini bisa dikembangkan dengan **VLSM**, misalnya `/28` (14 host) untuk HR dan Finance, serta `/29` (6 host) untuk IT.
- Setiap divisi berada pada *broadcast domain* sendiri (tersegmentasi). Komunikasi antar-divisi tetap berjalan karena diteruskan oleh router.

---

## ⚙️ Konfigurasi Perangkat & Pengujian

### 1. Konfigurasi Antarmuka Router (Gateway)

Router dikonfigurasi pada tiap port GigabitEthernet. Karena ketiga subnet terhubung langsung (*directly connected*) ke router, **tidak diperlukan routing statis maupun dinamis**; tabel routing otomatis memuat ketiga jaringan.

Ekuivalen konfigurasi CLI:

```
interface GigabitEthernet0/0
 ip address 192.168.1.1 255.255.255.192
 no shutdown
!
interface GigabitEthernet0/1
 ip address 192.168.1.65 255.255.255.192
 no shutdown
!
interface GigabitEthernet0/2
 ip address 192.168.1.129 255.255.255.192
 no shutdown
```

<div align="center">
  <table border="0" style="border-collapse: collapse; border: none;">
    <tr style="border: none;">
      <td align="center" style="border: none; padding: 10px;">
        <strong>Konfigurasi Divisi IT</strong><br><br>
        <img src="https://github.com/user-attachments/assets/e4f4255c-ab56-471f-ac1f-599de8ff4fc6" alt="Konfigurasi Router IT" width="250">
      </td>
      <td align="center" style="border: none; padding: 10px;">
        <strong>Konfigurasi Divisi HR</strong><br><br>
        <img src="https://github.com/user-attachments/assets/7c9961a2-91dc-4781-ac50-6a589917985b" alt="Konfigurasi Router HR" width="250">
      </td>
      <td align="center" style="border: none; padding: 10px;">
        <strong>Konfigurasi Divisi Finance</strong><br><br>
        <img src="https://github.com/user-attachments/assets/db7e75dc-834b-4199-b647-355372d3e694" alt="Konfigurasi Router Finance" width="250">
      </td>
    </tr>
  </table>
  <br>
  <em>(Keterangan: Screenshot konfigurasi IP Address dan status port pada router untuk masing-masing divisi.)</em>
</div>

### 2. Konfigurasi PC

Setiap PC dikonfigurasi dengan IP statis pada subnet divisinya, subnet mask `255.255.255.192`, dan default gateway sesuai alamat port router divisinya (lihat tabel alokasi di atas).

### 3. Pengujian Konektivitas Lintas Divisi (Ping Test)

Pengujian dilakukan untuk memastikan router meneruskan paket antar-subnet. Pada ping pertama, proses resolusi ARP dapat menyebabkan satu paket awal hilang sebelum balasan berikutnya sukses.

| Asal | Tujuan | Jenis Pengujian | Hasil |
| :--- | :--- | :--- | :--- |
| PC Divisi IT (`192.168.1.2`) | PC Divisi HR (`192.168.1.66`) | ICMP (Ping) | **Berhasil** |

<p align="center">
  <br>
  <strong>Opsi 1: Pengujian via PDU (Realtime Status)</strong>
  <br>
  <img src="https://github.com/user-attachments/assets/a31f5020-c336-4f3a-b8bb-dd89465a33c7" alt="Status Ping Sukses" width="600" style="margin-top: 5px; margin-bottom: 20px;">
  <br>
  <br>
  <strong>Opsi 2: Pengujian via CLI (Command Prompt)</strong>
  <br>
  <img src="https://github.com/user-attachments/assets/944f8e0b-387f-499b-ad5f-7705f82540d9" alt="Detail Command Prompt Ping" width="550" style="margin-top: 5px; margin-bottom: 15px;">
  <br>
  <em>(Keterangan: Bukti pengujian komunikasi lintas divisi dengan PDU dan perintah ping.)</em>
</p>

---

## 🚀 Panduan Penggunaan

1. Pastikan **Cisco Packet Tracer** sudah terpasang.
2. Unduh berkas proyek berformat **`.pkt`** pada repository ini.
3. Buka berkas tersebut di Packet Tracer untuk meninjau konfigurasi dan mengulang pengujian (misalnya ping antar-PC dari divisi yang berbeda).

---

## 🔭 Rencana Pengembangan

- Menerapkan **VLSM** agar alokasi alamat lebih efisien.
- Mengganti topologi menjadi **VLAN + router-on-a-stick** (satu link trunk ke router).
- Memberi hostname perangkat yang konsisten (misalnya `R-OFFICE`, `SW-IT`, `SW-HR`, `SW-FIN`) dan mengamankan akses konsol/VTY.
