# Fraud Detection API — QA Testing

API Testing Case Study

Project: Fraud Detection API (Node.js, Express, Sequelize)
Role: QA Tester
Testing Period: Juli 2026
Environment: Local (backend dijalankan lokal, database MySQL)
Tools: Postman (Collection Runner, automated assertion)

## Latar Belakang

Fraud Detection API adalah backend untuk mendeteksi transaksi mencurigakan berdasarkan beberapa faktor risiko (nominal transaksi, waktu, lokasi, dan frekuensi), dengan 3 role pengguna: admin, analis, dan user. Berbeda dari pengujian manual berbasis UI, di project ini saya melakukan API testing dengan terlebih dahulu membaca source code (controller, model, middleware) untuk memahami business logic sebelum menyusun test scenario di Postman, supaya test case yang dibuat menyasar logic yang sebenarnya, bukan hanya menebak dari luar.

Ruang lingkup pengujian meliputi autentikasi dan otorisasi berbasis role, manajemen kategori transaksi, manajemen aturan fraud, dan yang menjadi fokus utama: alur transaksi beserta perhitungan risk score dan penentuan statusnya (normal, suspicious, blocked).

## Pendekatan Pengujian

Test case disusun dalam satu collection Postman terstruktur per modul (Auth, Categories, Fraud Rules, Transactions), dengan setiap request dilengkapi automated assertion (`pm.test`) untuk memvalidasi status code, struktur response, dan kebenaran business logic. Seluruh collection dijalankan lewat Collection Runner, dengan token dan ID hasil create di-chain otomatis antar-request lewat collection variable.

Porsi pengujian terbesar dialokasikan ke modul Transactions dan Fraud Rules karena keduanya merupakan inti dari fitur fraud detection, sementara modul Categories diuji lebih ringan karena sifatnya CRUD generik.

## Ringkasan Eksekusi

| Modul         | Jumlah Test   | Fokus Pengujian                                                   |
|---------------|---------------|-------------------------------------------------------------------|
| Auth          | 17            | Registrasi, login, otorisasi per role, akses profil               |
| Categories    | 8             | CRUD dasar, validasi, otorisasi admin                             |
| Fraud Rules   | 10            | CRUD aturan fraud, validasi, otorisasi admin                      |
| Transactions  | 35            | Perhitungan risk score, penentuan status, otorisasi lintas role   |

Total 93 assertion dijalankan lewat Collection Runner, seluruhnya pass setelah dua putaran perbaikan.

## Temuan Utama

Selama proses pengujian, ditemukan dua hal yang cukup penting untuk dicatat:

- Endpoint Update mewajibkan payload lengkap. Empat test awalnya gagal karena middleware validasi yang sama digunakan untuk Create dan Update, sehingga field wajib pada Create ikut diwajibkan saat Update walaupun nilainya tidak berubah. Bukan bug yang menggagalkan sistem, tapi kurang ideal dari sisi desain API — idealnya endpoint update mendukung partial update.

- Keterbatasan pengujian pada faktor waktu. Bonus risk score untuk transaksi dini hari dihitung dari waktu server real-time, bukan dari input request, sehingga skenario ini tidak bisa dipicu secara konsisten lewat pengujian black box di luar jam tersebut.

Detail lengkap beserta bukti response ada di laporan pada tautan di bawah.

## Skill yang Didemonstrasikan

Pembacaan source code untuk menyusun test case berbasis business logic. Penyusunan automated API testing dengan Postman (`pm.test`, collection variable, request chaining). Pengujian otorisasi berbasis role (RBAC) dan proteksi endpoint. Analisis akar masalah saat test gagal, membedakan kesalahan setup dari bug aplikasi yang sebenarnya.

## Lampiran

Laporan lengkap dengan seluruh test case dan bukti response: [docs/API_Test_Report.md](./docs/API_Test_Report.md)

Collection Postman: [postman/FraudDetection.postman_collection.json](./postman/FraudDetection.postman_collection.json)

Seluruh screenshot: [screenshots/](./screenshots/)