# WU-TUCTF-2026
# Tjahaja Sinar Jaya Abadi Team

# Identitas

| Nama                          | NRP        |
| ----------------------------- | ---------- |
| Revalinda Bunga Nayla Laksono | 5027251011 |
| Dea Chrisna Butarbutar        | 5027251035 |
| Dian Hanna Simanjuntak        | 5027251116 |

# Ringkasan Flag

| No. | Nama Soal | Flag |
|:---:|---|---|
| 1 | Magic Star | `TUCTF{}` |
| 2 | Ordering | `TUCTF{wow_d0n1_yo3_l0V3_w1R3s@rk}` |
| 3 | Roast of the Month | `TUCTF{}` |
| 4 | SuperSync | `TUCTF{}` |
| 5 | Twenty-One Questions | `TUCTF{}` |
| 6 | Dangling Flags | `TUCTF{y@u_found_th3_d4ngling_c0mm1t}` |
| 7 | Faulty Archive | `TUCTF{W@tch_Out_f0r_Th3_Backup}` |
| 8 | Capture the Wrapped | `TUCTF{XJLAPTVNBKLEYLU}` |
| 9 | The Wheels on the (CAN)Bus | `TUCTF{th3_wh33l5_g0_r0und_and_r0und}` |
| 10 | Salt Shed | `TUCTF{s4lt_th3_r04ds_n0t_th3_st4ck_0a8d0283}` |
| 11 | Bootleg | `TUCTF{1f_u_h4d_7h3_ch4nc3_70_ch4ng3_ur_f473_w00dy4_1b8C1!ln}` |
| 12 | notplayingfair | `TUCTF{}` |
| 13 | Join The Discord  | `TUCTF{}` |
| 14 | Welcome | `TUCTF{w3lc0m3_t0_tuctf_2026}` |


# Soal 6 : Dangling Flags
**Nama Soal: Dangling Flags** <br>
**Kategori: Forensic (Git Forensics)**

Seorang developer meninggalkan rahasia di dalam repositori Git. Rahasia tersebut memberikan kredit tak terbatas kepada pelanggan, sehingga kita bisa mengambil camilan sepuasnya. 

## Penyelesaian

### 1. Pastikan repositori Git tersedia dan Periksa riwayat Git

Cek struktur repositoti git dan cari objek dangling

```bash
ls 
git fsck --lost-found
```
![alt text](documentations/dagling-flag-1.png)

### 2. Cari objek dangling

Gunakan `git fsck` untuk mencari objek yang tidak terjangkau:

```bash
git fsck --unreachable --lost-found
```
![alt text](documentations/dagling-flag-2.png)

Objek `dangling blob` adalah isi file lama yang masih tersimpan. Objek `dangling commit` adalah commit lama yang sudah tidak direferensikan.

### 4. Baca isi objek dangling

```bash
git show <hash-commit>
```
![alt text](documentations/dagling-flag-3.png)


---

## Flag

Ambil Flag yang Sesuai

Format flag:

```text
TUCTF{y@u_found_th3_d4ngling_c0mm1t}
```

# Soal 9: The Wheels on the (CAN) Bus
**Nama Soal: The Wheels on the (CAN) Bus** <br>
**Kategori: CAR**

Diberikan akses ke sebuah *test bench* kendaraan melalui:

```bash
nc chal.tuctf.com 30004
```

Kendaraan memiliki CAN bus yang terhubung ke terminal. Kita dapat mengirim frame CAN, mendengarkan lalu lintas bus, dan mengatur frame periodik. Petunjuk soal menyebutkan “lost connection to the wheels” dan “talk to each other over a CAN”, sehingga fokus analisis adalah komunikasi diagnostik kendaraan melalui CAN.

Tujuan: menemukan flag yang tersimpan di salah satu ECU kendaraan.
![alt text](documentations/CAN-bus-1.png)

---

## Penyelesaian

### 1. Identifikasi Protokol

Terminal menampilkan frame CAN dengan format:

```text
(timestamp) ID [length] data
```

ID diagnostik standar kendaraan biasanya:

- `7E0`–`7E7`: request dari tester ke ECU
- `7E8`–`7EF`: response dari ECU

Protokol diagnostik yang digunakan adalah **UDS (ISO 14229)** di atas **ISO-TP (ISO 15765-2)**.

Service UDS yang relevan untuk membaca data adalah:

```text
0x22 = ReadDataByIdentifier
```

Format request:

```text
7E0#03 22 F1 90
```

Keterangan:

- `03` = panjang payload UDS pada Single Frame ISO-TP
- `22` = service ReadDataByIdentifier
- `F1 90` = Data Identifier (DID)

### 2. Mencoba DID Umum

Pertama, coba DID standar `F190` (VIN) ke ECU `7E0`:

```text
listen 7E8
send 7E0#0322F190
```

Response:

```text
7E8 [8] 10 14 62 F1 90 56 43 41
```

Ini adalah **First Frame ISO-TP**:

- `10 14` = First Frame, total payload 0x14 = 20 byte
- `62` = positive response untuk service `0x22`
- `F1 90` = DID
- `56 43 41` = awal data ASCII `"VCA"`

Karena respons multi-frame, ECU menunggu **Flow Control** dari tester. Kirim:

```text
send 7E0#3000000000000000
```

Response lanjutan:

```text
7E8 [8] 21 52 30 53 49 4D 55 4C
7E8 [8] 22 41 54 45 44 30 30 31
```

Gabungkan payload:

```text
62 F1 90 56 43 41 52 30 53 49 4D 55 4C 41 54 45 44 30 30 31
```

Buang `62 F1 90`, decode ASCII:

```text
VCAR0SIMULATED001
```

Itu adalah VIN, bukan flag.

### 3. Mencoba DID Lain

Coba DID `F18C` ke ECU `7E0`:

```text
listen 7E8
send 7E0#0322F18C
send 7E0#3000000000000000
```

Response:

```text
7E8 [8] 10 0D 62 F1 8C 45 4E 47
7E8 [8] 21 30 30 30 30 30 34 32
```

Payload:

```text
62 F1 8C 45 4E 47 30 30 30 30 30 34 32
```

Buang `62 F1 8C`:

```text
45 4E 47 30 30 30 30 30 34 32
```

ASCII:

```text
ENG0000042
```

Ini adalah ECU serial number, bukan flag.

### 4. Scan ECU Lain

Karena ECU `7E0` dan `7E1` hanya mengembalikan data standar, coba ECU lain. Gunakan:

```text
listen diag
send 7E3#0322F1A0
```

Response:

```text
7EB [8] 10 27 62 F1 A0 54 55 43
```

Ini adalah First Frame dari ECU `7E3`:

- `10 27` = total payload 0x27 = 39 byte
- `62 F1 A0` = positive response untuk DID `F1A0`
- `54 55 43` = ASCII `"TUC"`

Karena ECU menunggu Flow Control, segera kirim:

```text
send 7E3#3000000000000000
```

Response Consecutive Frame:

```text
7EB [8] 21 54 46 7B 74 68 33 5F
7EB [8] 22 77 68 33 33 6C 35 5F
7EB [8] 23 67 30 5F 72 30 75 6E
7EB [8] 24 64 5F 61 6E 64 5F 72
7EB [8] 25 30 75 6E 64 7D AA AA
```

### 5. Reassembly Payload UDS

Gabungkan payload dari First Frame dan Consecutive Frame:

```text
62 F1 A0 54 55 43 54 46 7B 74 68 33 5F 77 68 33 33 6C 35 5F 67 30 5F 72 30 75 6E 64 5F 61 6E 64 5F 72 30 75 6E 64 7D
```

Buang awalan respons positif `62 F1 A0`, lalu decode sisa byte sebagai ASCII:
![alt text](documentations/CAN-bus-2.png)
---

## Flag

```text
TUCTF{th3_wh33l5_g0_r0und_and_r0und}
```

less is more, simple aja kata kak reva finance material woah woah woah     
to kaka dea IT08
![alt text](meme.jpg)

# Soal 14: Welcome
**Nama Soal: Welcome** <br>
**Kategori: CAR**

Pada soal ini, peserta diberikan deskripsi pembuka TUCTF 2026 yang secara langsung menampilkan flag dengan format `TUCTF{...}`.

## Penyelesaian
Tidak diperlukan proses analisis, eksploitasi, maupun penggunaan tools tambahan. Peserta hanya perlu membaca deskripsi soal, menemukan flag yang telah dicantumkan, kemudian memasukkannya ke dalam kolom submit pada platform CTF.

## Flag
```text
TUCTF{w3lc0m3_t0_tuctf_2026}
```




