# AquaSense

Penakar hujan otomatis buatan tim mahasiswa STT Terpadu Nurul Fikri, dikerjakan
untuk mata kuliah Internet of Things.

Alat di lapangan menghitung jungkitan sensor tipping bucket dan mengirim satu
paket tiap 10 menit ke server. Server mengubah jungkitan jadi milimeter hujan,
menampilkannya di dashboard, mengirim peringatan lewat email (Telegram bisa
dipasang), dan mengelompokkan intensitas hujan per jam dengan model Random
Forest yang dilatih dari data penakar hujan NEA Singapura. Sebagai pembanding,
server juga mengambil cuaca per jam dari Open-Meteo dan MET Norway di titik
alat.

Dashboard: **[ekomh29.biz.id](https://ekomh29.biz.id)**

```mermaid
flowchart LR
    A["Alat rg-02 / rg-01<br/>ESP8266 / ESP32"] -- "paket tiap 10 menit" --> B["aquasense-web-api<br/>Django + PostgreSQL"]
    B --> C["Dashboard"]
    B --> D["Peringatan<br/>email / Telegram"]
    E["aquasense-ml<br/>data latih + evaluasi"] -. "model" .-> B
    F["Open-Meteo<br/>MET Norway"] -. "cuaca per jam<br/>(pembanding)" .-> B
```

## Alat

| Kode    | Papan                          | Peran    |
| ------- | ------------------------------ | -------- |
| `rg-02` | Wemos D1 R1 (ESP8266) + shield | Utama    |
| `rg-01` | ESP32 DevKit V1                | Cadangan |

Sensornya tipping bucket dengan sensor hall A3144, 0,3510 mm per jungkitan.
Nilai ini dicek lewat uji tuang air dan uji hujan sungguhan pada 16 Desember
2026; hasil uji bisa dibuka dari Beranda rg-02 di dashboard.

## Repo

| Repo                 | Isi                                                                   |
| -------------------- | --------------------------------------------------------------------- |
| `aquasense-web-api`  | Server Django: terima paket, dashboard, peringatan, klasifikasi hujan |
| `aquasense-firmware` | Firmware alat ESP32 dan ESP8266, plus simulasi Wokwi                  |
| `aquasense-ml`       | Data latih, eksperimen, dan evaluasi model                            |

Ketiga repo masih private.

## Tim

| Nama                 | GitHub                                     |
| -------------------- | ------------------------------------------ |
| Eko Muchamad Haryono | [@ekomh170](https://github.com/ekomh170)   |
| Andhika Thata        | [@Akidnaa](https://github.com/Akidnaa)     |
| Nur Fadilah          | [@nrfdllhhh](https://github.com/nrfdllhhh) |
| Yossy Indra Kusuma   | [@Yossy123](https://github.com/Yossy123)   |
