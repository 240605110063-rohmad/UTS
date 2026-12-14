# utspraktikum — Pelacak Cuaca (UTS Praktikum)

aplikasi prakiraan cuaca dari UTS. Aplikasi sekarang

## Fitur

1. **Prakiraan cuaca berbasis lokasi**
   - Deteksi GPS otomatis saat aplikasi dibuka (`geolocator`).
   - Prakiraan 5 hari dari OpenWeather (koordinat, bukan nama kota).
   - Pencarian kota manual lewat geocoding sebagai alternatif bila izin
     lokasi ditolak.
   - Penanganan error terpisah: GPS mati, izin ditolak, izin permanen,
     timeout GPS, offline, API key salah, kuota habis, server error.
2. **Halaman informasi**
   - Tentang aplikasi, daftar fitur, sumber data, panduan pemakaian,
     tips kesehatan per kondisi cuaca, info pengembang.

## Menjalankan

### Konfigurasi API Key (Wajib)

API key OpenWeatherMap **tidak** ditanam di source code. Anda wajib menyiapkannya
agar aplikasi dapat mengambil data cuaca.

1. **Siapkan `env.json`**
   Salin `env.example.json` ke `env.json` lalu isi API key Anda:
   ```json
   {
     "OPENWEATHER_API_KEY": "MASUKKAN_API_KEY_ANDA"
   }
   ```
   `env.json` sudah masuk `.gitignore` sehingga aman tidak ter-commit.

2. **Menjalankan via Terminal**
   ```bash
   flutter run --dart-define-from-file=env.json
   ```

3. **Menjalankan via Android Studio**
   Kami telah menyediakan konfigurasi Run **`utspraktikum (env.json)`**.
   Cukup pilih konfigurasi tersebut di toolbar atas, lalu tekan **Run** / **Debug**.
   Jika belum ada, tambahkan konfigurasi Flutter baru dengan argumen:
   `--dart-define-from-file=env.json` di kolom *Additional run args*.

### Build APK debug
```bash
flutter build apk --debug --dart-define-from-file=env.json
```
Hasil: `build/app/outputs/flutter-apk/app-debug.apk`


## Teknologi

| Kebutuhan | Paket / layanan |
|---|---|
| Cuaca, geocoding, reverse geocoding | OpenWeatherMap API (api.openweathermap.org) |
| Lokasi perangkat | `geolocator` |
| Penyimpanan pengaturan | `shared_preferences` |
| HTTP | `http` |
| Format tanggal/angka | `intl` |

## Struktur kode

```
lib/
├── main.dart                     # bootstrap + injeksi AppState
├── config/
│   ├── api_config.dart           # host/path API + URL zikir
│   └── app_info.dart             # identitas aplikasi & pengembang
├── models/
│   ├── weather.dart              # cuaca saat ini (+ koordinat)
│   ├── forecast.dart             # prakiraan harian
│   ├── weather_bundle.dart       # cuaca + prakiraan + label lokasi
│   ├── geo_place.dart            # hasil geocoding
│   ├── device_location.dart      # koordinat GPS
├── services/
│   ├── weather_service.dart      # OpenWeather (koordinat + geocoding)
│   ├── location_service.dart     # geolocator + pemetaan error
│   ├── settings_store.dart       # SharedPreferences
│   └── app_exception.dart        # exception domain
├── state/app_state.dart          # lokasi aktif, cuaca, pengaturan
├── pages/
│   ├── home_shell.dart           # navigasi 4 tab
│   ├── weather_home_page.dart    # GPS + pencarian kota + prakiraan
│   └── information_page.dart
└── ui/app_style.dart             # warna, gradasi, kartu
```

## Pengujian

```bash
flutter analyze
flutter test
```

Cakupan: 48 pengujian (service cuaca, service jadwal salat, service zikir,
perencana notifikasi, AppState, widget halaman, navigasi, error handling).
Laporan pengembangan lengkap ada di [LAPORAN.md](LAPORAN.md).
