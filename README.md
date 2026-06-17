# Lemonade

Aplikasi Android sederhana berbasis Kotlin dan Jetpack Compose yang mensimulasikan proses pembuatan air lemon (lemonade) melalui empat tahapan interaktif.

## Deskripsi

Lemonade adalah aplikasi mini yang mengajak pengguna untuk membuat segelas air lemon dari awal hingga akhir. Pengguna cukup mengetuk gambar yang tampil di layar untuk berpindah dari satu tahap ke tahap berikutnya.

## Alur Aplikasi

Aplikasi berjalan dalam empat tahap yang berulang:

1. Pilih Lemon
   Ketuk pohon lemon untuk memilih satu buah lemon.
2. Peras Lemon
   Ketuk lemon secara berulang untuk memerasnya. Jumlah ketukan ditentukan secara acak antara 1 sampai 6 kali.
3. Minum
   Ketuk gelas berisi air lemon untuk meminumnya.
4. Mulai Lagi
   Ketuk gelas kosong untuk kembali ke tahap pertama.

## Fitur

- Antarmuka sederhana menggunakan Jetpack Compose dan Material 3.
- Mendukung tema terang dan gelap.
- Konten digambar sepenuhnya menggunakan Compose Shapes, tidak memerlukan aset gambar tambahan di luar vektor bawaan.
- Navigasi antar tahap berbasis state menggunakan `remember` dan `mutableIntStateOf`.

## Teknologi yang Digunakan

- Bahasa pemrograman: Kotlin
- UI Toolkit: Jetpack Compose
- Desain: Material 3
- Build System: Gradle (Kotlin DSL)
- Minimum SDK: 24
- Target SDK: 36
- Versi Kotlin: 2.2.10
- Versi Android Gradle Plugin: 9.1.1
- Compose BOM: 2026.02.01

## Struktur Proyek

```
Lemonade/
├── app/
│   └── src/
│       └── main/
│           ├── java/com/example/diceroller/
│           │   ├── MainActivity.kt
│           │   └── ui/theme/
│           │       ├── Color.kt
│           │       ├── Theme.kt
│           │       └── Type.kt
│           ├── res/
│           │   ├── drawable/
│           │   └── values/
│           └── AndroidManifest.xml
├── build.gradle.kts
├── settings.gradle.kts
└── gradle/
    └── libs.versions.toml
```

Penjelasan singkat:

- `MainActivity.kt` berisi logika utama aplikasi, termasuk alur empat tahap dan komponen `LemonTextAndImage` yang menampilkan gambar beserta teks instruksi.
- `ui/theme/Theme.kt` mengatur skema warna terang, gelap, serta dukungan dynamic color pada Android 12 ke atas.
- `ui/theme/Color.kt` berisi definisi warna untuk tema terang dan gelap.
- `ui/theme/Type.kt` berisi konfigurasi tipografi Material 3.

## Cara Menjalankan

1. Clone repository ini.
2. Buka proyek menggunakan Android Studio (disarankan versi yang mendukung AGP 9.x dan Kotlin 2.2.x).
3. Tunggu proses sinkronisasi Gradle hingga selesai.
4. Hubungkan perangkat Android atau jalankan emulator dengan API level 24 atau lebih baru.
5. Tekan tombol Run untuk membangun dan menjalankan aplikasi.

## Pengujian

Proyek ini sudah dilengkapi dengan konfigurasi pengujian bawaan Android Studio:

- Unit test menggunakan JUnit 4 pada direktori `app/src/test`.
- Instrumented test menggunakan AndroidX Test dan Espresso pada direktori `app/src/androidTest`.

Untuk menjalankan seluruh test:

```
./gradlew test
./gradlew connectedAndroidTest
```

