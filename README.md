# Season Wallpaper

Live wallpaper 4 musim dengan transisi mosaic yang menyapu dari kanan ke kiri (gaya OriginOS).
Gambar tiap musim bisa kamu pilih sendiri dari galeri lewat aplikasinya.

## Cara dapat APK (tanpa Android Studio)

1. Buat repo baru di GitHub.
2. Upload **isi** folder ini ke repo (jangan upload file zip-nya langsung, ekstrak dulu).
   Pastikan folder tersembunyi `.github` ikut terupload.
3. Buka tab **Actions** di repo, pilih workflow **Build APK**, lalu **Run workflow**
   (atau otomatis jalan setiap push ke `main`).
4. Tunggu 3-5 menit sampai hijau, buka run-nya, lalu download artifact
   **SeasonWallpaper-debug-apk** di bagian bawah. Di dalam zip itu ada file `.apk`.
5. Install APK di HP (izinkan install dari sumber tidak dikenal).

## Cara pakai

1. Buka aplikasi **Season Wallpaper**.
2. Tap tiap kotak (Spring/Summer/Autumn/Winter) untuk memilih gambar. Pakai gambar
   portrait supaya pas di layar. Kalau tidak dipilih, dipakai gambar bawaan.
3. Atur sudut miring dengan slider (makin kecil = makin sensitif).
4. Tap **Pasang sebagai wallpaper**, lalu **Set wallpaper**.
5. Miringkan HP ke kanan = musim berikutnya, ke kiri = musim sebelumnya. Setelah ganti,
   HP harus kembali hampir tegak dulu sebelum bisa memicu transisi lagi.
   Kalau arahnya kebalik di HP kamu, centang **Balik arah** di aplikasi.

## Ubah tampilan efek

Semua ada di `app/src/main/java/com/seasonwall/app/SeasonWallpaperService.java`, bagian atas:

| Konstanta  | Fungsi                                   |
|------------|------------------------------------------|
| `TRANS_MS` | Durasi transisi (ms) setelah HP dimiringkan |
| `BAND`     | Lebar pita mosaic (x lebar layar)        |
| `SLICES`   | Jumlah irisan di pita (lebih banyak = lebih halus) |
| `LV`       | Ukuran blok mosaic dalam px              |

## Build di Android Studio

Buka folder ini di Android Studio (Giraffe atau lebih baru, JDK 17), tunggu sync,
lalu Build > Build APK(s).
