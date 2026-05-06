# Jam Digital Arduino dengan LCD 20x4, RTC DS3231, dan Buzzer

Proyek ini adalah implementasi jam digital menggunakan Arduino Uno yang menampilkan waktu, tanggal, dan hari pada LCD 20x4. Proyek ini menggunakan modul RTC DS3231 untuk menjaga akurasi waktu dan buzzer untuk memberikan bunyi detik setiap detik.

## Fitur

- **Tampilan Waktu Real-Time**: Menampilkan jam, menit, dan detik yang diperbarui setiap detik.
- **Tampilan Tanggal dan Hari**: Menampilkan hari dalam bahasa Indonesia, tanggal, bulan, dan tahun.
- **Bunyi Detik**: Buzzer memberikan nada singkat setiap detik untuk indikasi waktu.
- **Akurasi Tinggi**: Menggunakan RTC DS3231 yang memiliki akurasi tinggi dan baterai cadangan.
- **Tampilan LCD 20x4**: Layar LCD besar untuk tampilan yang jelas.

## Hardware yang Dibutuhkan

- Arduino Uno
- LCD 20x4 (dengan modul I2C atau pin langsung)
- Modul RTC DS3231
- Buzzer pasif
- Kabel jumper
- Breadboard (opsional)
- Baterai CR2032 untuk RTC (opsional, untuk baterai cadangan)

## Wiring (Koneksi)

Berikut adalah koneksi antara komponen:

### LCD 20x4 ke Arduino Uno:
- RS (Register Select) → Pin 7
- E (Enable) → Pin 6
- D4 → Pin 5
- D5 → Pin 4
- D6 → Pin 3
- D7 → Pin 2
- VSS (GND) → GND
- VDD (VCC) → 5V
- V0 (Contrast) → Potensiometer atau GND (untuk kontras)
- A (Anode LED) → 5V (melalui resistor 220Ω)
- K (Cathode LED) → GND

### RTC DS3231 ke Arduino Uno:
- SDA → Pin A4
- SCL → Pin A5
- VCC → 5V
- GND → GND

### Buzzer ke Arduino Uno:
- Pin positif buzzer → Pin 8
- Pin negatif buzzer → GND

## Instalasi

1. **Instal PlatformIO**: Pastikan PlatformIO terinstal di VS Code atau IDE lainnya.

2. **Clone atau Download Proyek**: Salin folder proyek ini ke direktori PlatformIO Projects Anda.

3. **Install Dependencies**: PlatformIO akan secara otomatis mengunduh library yang diperlukan berdasarkan `platformio.ini`:
   - RTClib (untuk RTC DS3231)
   - LiquidCrystal (untuk LCD)

4. **Upload ke Arduino**: Hubungkan Arduino Uno ke komputer, lalu build dan upload kode menggunakan PlatformIO.

## Penggunaan

1. Setelah upload, Arduino akan menampilkan pesan "JAM DIGITAL" dan "LAB ROBOTIK" selama 1 detik.
2. Layar akan menampilkan:
   - Baris 1: Hari, Tanggal/Bulan/Tahun (contoh: Senin, 06/05/2026)
   - Baris 2: Jam:Menit:Detik (contoh: 14,25,30)
   - Baris 3: Kosong
   - Baris 4: " SMP BQ Islamic BS Bogor "
3. Buzzer akan berbunyi singkat setiap detik.

### Pengaturan Waktu Awal

Jika RTC kehilangan daya (pertama kali atau baterai habis), waktu akan diset otomatis ke waktu kompilasi kode. Untuk mengatur waktu manual, Anda dapat memodifikasi kode di bagian `setup()`.

## Simulasi

Proyek ini dapat disimulasikan menggunakan Wokwi. File `wokwi.toml` dan `diagram.json` sudah disiapkan untuk simulasi.

## Troubleshooting

- **LCD tidak menampilkan apa-apa**: Periksa kontras LCD dengan mengatur potensiometer V0.
- **Waktu tidak akurat**: Pastikan RTC DS3231 terhubung dengan benar dan baterai cadangan terpasang.
- **Buzzer tidak berbunyi**: Periksa koneksi buzzer ke pin 8 dan GND.

## Lisensi

Proyek ini dibuat untuk tujuan edukasi. Silakan gunakan dan modifikasi sesuai kebutuhan.

## Kontribusi

Jika Anda ingin berkontribusi, silakan buat pull request atau laporkan issue.