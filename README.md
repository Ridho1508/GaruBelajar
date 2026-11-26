# Garu Belajar (aplikasi_belajar_anak)

**Nama:** Ridho Safutra | **NIM:** 20240040121 | **Kelas:** TI24G Software

## Tema dan alasan memilih

Garu Belajar adalah aplikasi belajar interaktif untuk anak usia PAUD. Anak
belajar mengenal hewan, angka, warna, dan bentuk bersama Garu, burung garuda
kecil sebagai maskot. Aku memilih tema ini karena anak kecil belum bisa
membaca, jadi aplikasinya perlu gambar, suara, dan tombol yang besar, dan
temanya cocok dipetakan ke tiga jenis data di tugas ini.

> TODO: ubah alasan di atas dengan kata-katamu sendiri.

## Pemetaan data

| Jenis data | Model | Keterangan |
|---|---|---|
| Data utama | `Materi` | Materi belajar per kategori (Hewan, Angka, Warna & Bentuk) |
| Data aksi | `Misi` | Misi belajar yang bisa dicentang; punya `copyWith()` |
| Data informasi | `TipOrangTua` | Tips untuk orang tua yang mendampingi anak belajar |

## Halaman (NavigationBar)

1. **Beranda**: sapaan Garu, materi untuk kategori terpilih (data utama), dan
   misi yang belum selesai (data aksi).
2. **Belajar**: `SegmentedButton` tiga segmen (Hewan, Angka, Warna). Materi
   Hewan membuka kuis interaktif bersama Garu.
3. **Misi**: checklist dengan `CheckboxListTile`; misi yang dicentang pindah
   ke bagian Selesai. Tab ini punya badge jumlah misi yang belum selesai.
4. **Tips** (fitur buatan sendiri): daftar tips untuk orang tua, bisa
   difilter per kategori.

## Fitur buatan sendiri: Tips Orang Tua

Halaman ini menampilkan data informasi dari `TipRepository`. Orang tua bisa
membaca saran mendampingi anak belajar dan memfilternya per kategori
(Semua, Umum, Hewan, Angka, Warna & Bentuk). Logikanya ada di
`TipsViewModel` dan sudah punya test.

## Arsitektur

Arsitektur berlapis: **View, ViewModel, Repository, Service**.

```
lib/
├── main.dart, app.dart
├── config/dependencies.dart       (MultiProvider)
├── domain/models/                 (Materi, Misi, TipOrangTua, Question)
├── data/
│   ├── services/                  (GaruService, QuizService)
│   └── repositories/              (Materi, Misi, Tip, Quiz)
└── ui/
    ├── core/  shell/  home/  belajar/  misi/  tips/  quiz/
```

## Cara menjalankan

```
flutter pub get
flutter run
flutter test
```

## Screenshot

><img width="739" height="1600" alt="WhatsApp Image 2026-11-24 at 02 31 21 (1)" src="https://github.com/user-attachments/assets/8aee005e-3bd7-4423-8976-a189c55ca3ef" />
<img width="739" height="1600" alt="WhatsApp Image 2026-11-24 at 02 31 21" src="https://github.com/user-attachments/assets/2b41a2b9-57c8-4df8-a625-ea685149250c" />
<img width="739" height="1600" alt="WhatsApp Image 2026-11-24 at 02 31 24" src="https://github.com/user-attachments/assets/8b95725a-03e3-4b2b-8fd4-54ce72421911" />
<img width="739" height="1600" alt="WhatsApp Image 2026-11-24 at 02 31 23" src="https://github.com/user-attachments/assets/14c65f87-6255-4987-af11-5891b0a78d48" />
<img width="739" height="1600" alt="WhatsApp Image 2026-11-24 at 02 31 23 (3)" src="https://github.com/user-attachments/assets/d397c620-a304-4c4b-8f8b-b4f659e5e167" />
<img width="739" height="1600" alt="WhatsApp Image 2026-11-24 at 02 31 23 (2)" src="https://github.com/user-attachments/assets/5f348a89-dc23-4d67-bc9b-0de713f88302" />
<img width="739" height="1600" alt="WhatsApp Image 2026-11-24 at 02 31 23 (1)" src="https://github.com/user-attachments/assets/fbd5bab8-a776-445e-90f0-620eac7e009b" />
<img width="739" height="1600" alt="WhatsApp Image 2026-11-24 at 02 31 22" src="https://github.com/user-attachments/assets/076a8c6e-ea63-4028-ba1b-f8222591dc7d" />
<img width="739" height="1600" alt="WhatsApp Image 2026-11-24 at 02 31 22 (2)" src="https://github.com/user-attachments/assets/fe9dc2dc-94c3-4b7a-a8d8-a70f4d528433" />
<img width="739" height="1600" alt="WhatsApp Image 2026-11-24 at 02 31 22 (1)" src="https://github.com/user-attachments/assets/a09b1c4c-5423-4e06-bf75-c4cc585688b0" />


## Hasil flutter test

flutter test
00:11 +3: All tests passed!
