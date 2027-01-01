# PelemZamanNow

Aplikasi Android (Java) untuk melihat film populer dan mencari film. Data dari TMDB.

## Yang bisa dicoba

- Buka aplikasinya untuk melihat daftar film populer.
- Ketik judul, lalu tekan **Cari Film**.
- Ketuk satu film untuk melihat detailnya.

## Isi proyek

- `MainActivity.java`: daftar dan pencarian film
- `MyPelemLoader.java`: mengambil data dari TMDB di latar belakang
- `ListPelemAdapter.java`: menampilkan film dalam RecyclerView
- `DetailPelemActivity.java`: halaman detail
- `Pelem.java`: data satu film

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 5.0 (API 21) ke atas
- Koneksi internet saat aplikasi dipakai

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/PelemZamanNow.git
   ```

2. Buat API key sendiri di [TMDB](https://www.themoviedb.org/settings/api), lalu isikan ke `MyTMDBKey` di `gradle.properties`.
3. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
4. Tunggu sinkronisasi Gradle selesai, pilih emulator atau ponsel, lalu tekan **Run**.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd PelemZamanNow
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Catatan

- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.3. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.

## Sumber

Data film berasal dari [TMDB](https://www.themoviedb.org/). Proyek ini tidak berafiliasi dengan TMDB.
