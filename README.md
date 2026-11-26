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

> TODO: tambahkan screenshot tiap tab (Beranda, Belajar, Misi, Tips),
> Beranda sebelum dan sesudah sebuah misi dicentang.

## Hasil flutter test

flutter test
00:11 +3: All tests passed!
