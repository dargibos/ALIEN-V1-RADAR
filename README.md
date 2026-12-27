# ALIEN ENGINE V1 RADAR (APK Terpisah)

Proyek Capacitor Android mandiri dengan `appId` dan penyimpanan lokal **100% terpisah** dari V1 lama maupun Pro V2:
- **Package Name (`appId`):** `com.alienengine.v1radar`
- **Nama Aplikasi:** `ALIEN V1 RADAR`
- **Namespace Storage:** `v1_radar` (`bh_alien_24h_db_v1_radar`, dll.)
- **Cache SW:** `alien-engine-v1-radar-cache-v1`

## Cara Build APK di GitHub (Dari HP)
1. Buat repository GitHub baru (misal: `ALIEN-ENGINE-V1-RADAR`).
2. Ekstrak `ALIEN_ENGINE_V1_RADAR_APK.zip`, lalu upload seluruh isinya ke root branch `main` (pastikan folder `.github/workflows/build-apk.yml` dan `www/` ikut terunggah).
3. Buka tab **Actions** → tunggu centang hijau → unduh artifact **`ALIEN-ENGINE-V1-RADAR-APK`** → ekstrak → instal `app-debug.apk`.
