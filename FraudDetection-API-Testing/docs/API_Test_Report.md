# Fraud Detection API — Test Report

Project: Fraud Detection API (Node.js, Express, Sequelize)
Role: QA Tester
Testing Period: Juli 2026
Environment: Local (Postman, backend dijalankan lokal)
Tools: Postman (Collection Runner), review source code untuk menyusun test scenario

## Latar Belakang

Fraud Detection API adalah backend untuk mendeteksi transaksi mencurigakan berdasarkan beberapa faktor risiko, dengan 3 role pengguna: admin, analis, dan user. Berbeda dari pengujian Joy Dental yang murni black box, di project ini saya sempat membaca source code (controller, model, middleware) untuk memahami business logic sebelum menyusun test scenario, supaya test case yang dibuat benar-benar menyasar logic penting, bukan sekadar cek status code.

Ruang lingkup pengujian meliputi autentikasi dan otorisasi (3 role), manajemen kategori transaksi, manajemen aturan fraud, dan yang menjadi fokus utama: alur transaksi beserta perhitungan risk score dan penentuan status (normal, suspicious, blocked).

## Business Logic yang Diuji

Risk score dihitung dari 4 faktor:

- Nominal transaksi lebih dari 50 juta: +40 poin
- Transaksi terjadi pada dini hari (00.00–05.00): +20 poin
- Lokasi transaksi tidak diisi atau "unknown": +10 poin
- Frekuensi transaksi user yang sama mencapai 5 kali atau lebih dalam 1 jam terakhir: +30 poin

Total skor lalu menentukan status: 70 ke atas menjadi blocked, 40 ke atas menjadi suspicious, di bawah itu normal.

Untuk memastikan risk scoring benar-benar bekerja bertingkat, tiga skenario berikut sengaja dirancang berdampingan agar progresinya terlihat jelas:

Transaksi normal - nominal kecil, lokasi diisi, frekuensi rendah:

[Response transaksi normal](../screenshots/06-response-transaction-normal.png)

Transaksi suspicious -  nominal di atas 50 juta:

[Response transaksi suspicious](../screenshots/07-response-transaction-suspicious.png)

Transaksi blocked - kombinasi nominal besar dan frekuensi tinggi dalam 1 jam:

[Response transaksi blocked](../screenshots/08-response-transaction-blocked.png)

## Pendekatan Pengujian

Testing dilakukan lewat Postman, dengan test case disusun dalam collection terstruktur per modul (Auth, Categories, Fraud Rules, Transactions) dan dijalankan otomatis lewat Collection Runner. Setiap request dilengkapi assertion (`pm.test`) untuk memvalidasi status code, struktur response, dan yang terpenting untuk modul Transactions, kebenaran hasil perhitungan risk score dan status berdasarkan skenario data yang dikirim.

Modul Transactions dan Fraud Rules mendapat porsi pengujian paling banyak karena merupakan inti dari fitur fraud detection. Modul Categories diuji lebih ringan karena sifatnya CRUD generik tanpa business logic khusus.

## Ringkasan Eksekusi

| Modul         | Jumlah Test   | Fokus Pengujian                                                                       |
|---------------|---------------|---------------------------------------------------------------------------------------|
| Auth          | 17            | Registrasi, login, otorisasi per role, akses profil                                   |
| Categories    | 8             | CRUD dasar, validasi, otorisasi admin                                                 |
| Fraud Rules   | 10            | CRUD aturan fraud, validasi, otorisasi admin                                          |
| Transactions  | 35            | Perhitungan risk score, penentuan status, otorisasi lintas role, akses data per role  |

Total 93 assertion dijalankan lewat Collection Runner. Hasil akhir: seluruh test pass setelah dua putaran perbaikan (lihat bagian Temuan di bawah).

![Summary hasil Collection Runner](../screenshots/01-collection-runner-summary.png)

## Autentikasi dan Otorisasi (RBAC)

Sistem membagi akses berdasarkan 3 role (admin, analis, user), diverifikasi lewat JWT yang berisi role di dalamnya:

![Response login dengan token](../screenshots/02-login-response-token.png)

Otorisasi diuji dengan mencoba akses endpoint yang dibatasi menggunakan role yang salah, memastikan sistem menolak dengan status 403, bukan cuma mengandalkan token valid tanpa cek role:

![Response 403 role tidak sesuai](../screenshots/03-response-403-wrong-role.png)

## Validasi Input dan Proteksi Endpoint

Selain skenario positif, setiap endpoint penting diuji dengan input tidak valid maupun tanpa autentikasi, untuk memastikan validasi dan proteksi endpoint benar-benar aktif, bukan cuma di frontend:

![Response 400 validasi input](../screenshots/04-response-400-validation.png)

![Response 401 tanpa token](../screenshots/05-response-401-no-token.png)

## Alur Review oleh Analis

Transaksi yang berstatus suspicious atau blocked perlu ditinjau ulang oleh analis atau admin sebelum dianggap selesai. Alur ini diuji dari sisi fungsional maupun otorisasinya:

![Response review transaksi oleh analis](../screenshots/09-response-review-transaction.png)

Role user tidak diberi akses ke proses review ini:

![Response 403 review oleh user](../screenshots/10-response-403-review-by-user.png)

## Data Access Scoping

Selain otorisasi berbasis role, sistem juga membatasi data yang ditampilkan berdasarkan kepemilikan — user dengan role biasa hanya bisa melihat transaksinya sendiri, sementara admin dan analis bisa melihat semua:

![Response data transaksi hanya milik sendiri](../screenshots/11-response-user-sees-own-only.png)

## Contoh Test Case — Transactions (Core Logic)

| Test Case                         | Skenario                                                              | Expected Result                                               |
|-----------------------------------|-----------------------------------------------------------------------|---------------------------------------------------------------|   
| Transaksi normal                  | Nominal kecil, lokasi diisi, frekuensi rendah                         | Status normal, risk score rendah                              |
| Transaksi nominal besar           | Nominal di atas 50 juta                                               | Risk score minimal 40, status suspicious atau blocked         |
| Nominal besar + lokasi kosong     | Nominal di atas 50 juta, field lokasi tidak dikirim                   | Location otomatis menjadi "unknown", risk score minimal 50    |
| Kombinasi nominal + frekuensi     | Nominal besar, dikirim setelah 5 transaksi lain dalam 1 jam terakhir  | Risk score minimal 70, status blocked                         |
| Input tanpa nominal               | Field amount tidak dikirim                                            | Status 400                                                    |
| Nominal nol atau negatif          | amount 0 atau kurang dari 0                                           | Status 400                                                    |
| Akses transaksi milik user lain   | User dengan role user mengakses transaksi milik user lain lewat ID    | Status 403                                                    |
| Review transaksi oleh user biasa  | Role user mencoba review status transaksi                             | Status 403 (hanya analis/admin yang diizinkan)                |
| Update transaksi oleh analis      | Role analis mencoba update transaksi                                  | Status 403 (hanya admin yang diizinkan)                       |

## Temuan

## 1. Keterbatasan pengujian pada faktor waktu

Bonus risk score untuk transaksi dini hari dihitung dari waktu server saat request diterima (`new Date()`), bukan dari data yang dikirim di body request. Ini berarti skenario "transaksi dini hari" tidak bisa dipicu secara konsisten lewat pengujian black box kecuali dijalankan pada rentang jam tersebut. Untuk mendukung pengujian yang lebih reliable, disarankan agar waktu transaksi bisa diterima sebagai parameter opsional di request (khusus untuk kebutuhan testing), atau disediakan mekanisme lain untuk mensimulasikan waktu.

##2. Endpoint Update mewajibkan payload lengkap, bukan partial update

Awalnya ditemukan 4 test gagal pada endpoint Update Category dan Update Fraud Rule, dengan response 400 dan pesan bahwa nama wajib diisi meskipun request hanya bermaksud mengubah field lain (misalnya description). Setelah ditelusuri, penyebabnya adalah middleware validasi (`validateCategory`, `validateFraudRule`) yang sama dipakai untuk endpoint Create dan Update, sehingga field wajib pada Create ikut diwajibkan juga saat Update walaupun nilainya tidak berubah.

Ini bukan bug yang membuat sistem gagal berfungsi, karena selama field wajib disertakan, update tetap berhasil. Namun dari sisi desain API, ini kurang ideal — pola umum untuk endpoint update (khususnya PATCH atau PUT yang dimaksudkan sebagian) adalah mendukung partial update tanpa mengharuskan seluruh field wajib dikirim ulang. Direkomendasikan agar middleware validasi untuk Update dipisah dari Create, atau field wajib hanya divalidasi jika memang dikirim di body.

## Skill yang Didemonstrasikan

Pembacaan source code untuk menyusun test case berbasis business logic, bukan hanya asumsi dari luar. Penyusunan API test menggunakan Postman dengan automated assertion (`pm.test`). Pengelolaan collection variable untuk chaining antar-request (token, ID hasil create). Analisis akar masalah saat test gagal, membedakan antara bug environment/setup dan bug aplikasi yang sebenarnya. Observasi terhadap kualitas desain API di luar sekadar lulus/gagal test.

## Lampiran

Collection Postman: [../postman/FraudDetection.postman_collection.json](../postman/FraudDetection.postman_collection.json)

Seluruh screenshot: [../screenshots/](../screenshots/)