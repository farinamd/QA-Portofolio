# Joy Dental - Patient Reservation System
QA Testing Case Study

Project: Joy Dental - Sistem Reservasi Pasien (Web App, v1.0)
Role: QA Tester
Testing Period: Desember 2025
Environment: Web Application (Browser Desktop)
Tools: Manual Testing, Excel untuk dokumentasi test case & bug report

## Latar Belakang

Joy Dental adalah aplikasi web untuk manajemen reservasi pasien klinik gigi, dengan 3 role pengguna: Pasien, Dokter, dan Admin. Saya bertugas melakukan Functional Testing dan User Acceptance Testing (UAT) di ketiga role tersebut, lalu mendokumentasikan seluruh temuan dalam bentuk test case dan bug report.

Ruang lingkup pengujian meliputi registrasi dan validasi data pasien (NIK, email, duplikasi akun), login dan autentikasi di semua role, manajemen dokter dan jadwal praktik, alur reservasi (buat, lihat tiket antrian, reschedule, batalkan), riwayat reservasi dan konsultasi, panel admin (CRUD dokter/pasien, laporan, export PDF, pengaturan sistem), serta session dan logout management.

Di luar ruang lingkup: pembayaran online, integrasi rekam medis, notifikasi email/SMS, fitur chat dokter, dan mobile responsiveness.

## Pendekatan Pengujian

Pengujian dilakukan dalam dua tahap. Functional Testing untuk verifikasi fitur inti berjalan sesuai spesifikasi dari sisi teknis alur aplikasi, dan UAT untuk simulasi penggunaan nyata dari sudut pandang masing-masing role, memastikan sistem siap dipakai end-user.

Setiap test case didokumentasikan dengan struktur: Test ID, Title, Precondition, Test Steps, Test Data, Expected Result, Actual Result, Status, Severity, dan Priority.

## Ringkasan Eksekusi

| Scope                 | Total TC  | Pass  | Fail  | Pass Rate |
|-----------------------|-----------|-------|-------|-----------|
| Functional Testing    | 14        | 12    | 2     | 85.71%    |
| UAT - Role Pasien     | 14        | 12    | 2     | 85.71%    |
| UAT - Role Dokter     | 14        | 12    | 2     | 85.71%    |    
| UAT - Role Admin      | 17        | 14    | 3     | 82.35%    |
| Total                 | 59        | 50    | 9     | 84.75%    |

Verdict akhir: Not Ready for Release. Ditemukan 9 bug (8 High, 1 Medium) yang perlu diperbaiki sebelum go-live.

## Contoh Test Case

Beberapa test case yang mewakili variasi skenario yang diuji, baik positive, negative, maupun validasi:

| Test ID    | Title                                | Expected Result                                               | Status    | Severity  |
|------------|--------------------------------------|---------------------------------------------------------------|-----------|-----------|
| TC-FT-01   | Register dengan data lengkap & valid | Akun terbuat, notifikasi sukses muncul                        | Pass      | Low       |
| TC-FT-02   | Register dengan NIK < 16 digit       | Error "NIK harus 16 digit", form tidak tersubmit              | Pass      | Medium    |
| TC-FT-06   | Login dengan password salah          | Error muncul, tanpa hint field mana yang salah                | Pass      | High      |
| TC-FT-09   | Buat reservasi/janji temu            | Reservasi tersimpan, tiket antrian ter-generate               | Pass      | High      |
| TC-FT-12   | Reschedule reservasi                 | Jadwal ter-update, notifikasi sukses                          | Fail      | High      |
| TC-FT-14   | Logout dari sistem                   | Session berakhir, tidak bisa akses dashboard tanpa login ulang| Fail      | High      |
| TC-UAT-A15 | Export laporan ke PDF (Admin)        | File PDF berhasil di-generate & ter-download                  | Fail      | Medium    |

Full test case sheet (59 test case, semua role) ada di file Excel pada lampiran di bawah.

## Bug Report

Total 9 bug ditemukan, 8 High severity dan 1 Medium severity, seluruhnya berstatus Open pada saat pengujian.

| Bug ID    | Title                                                     | Module        | Severity  | Priority  |
|-----------|-----------------------------------------------------------|---------------|-----------|-----------|
| BUG-001   | Reschedule button tidak merespons                         | Reservasi     | High      | P1        |
| BUG-002   | Session tidak berakhir setelah logout (Pasien)            | Autentikasi   | High      | P1        |
| BUG-003   | Reschedule gagal + slot lama tidak dilepas (UAT Pasien)   | Reservasi     | High      | P1        |
| BUG-004   | Session persists setelah logout (UAT Pasien)              | Autentikasi   | High      | P1        |
| BUG-005   | Login pertama dokter (akun baru dari admin) gagal         | Autentikasi   | High      | P1        |
| BUG-006   | Session persists setelah logout (UAT Dokter)              | Autentikasi   | High      | P1        |
| BUG-007   | Default admin account tidak ter-seed saat deploy          | Autentikasi   | High      | P1        |
| BUG-008   | Export laporan ke PDF gagal - JS error                    | Laporan       | Medium    | P2        |
| BUG-009   | Session persists setelah logout (UAT Admin)               | Autentikasi   | High      | P1        |

### Root Cause Analysis

Daripada melaporkan 9 bug sebagai temuan terpisah, saya kelompokkan berdasarkan akar masalah supaya tim developer lebih mudah memprioritaskan perbaikan.

Session Management (BUG-002, 004, 006, 009 - 4 bug di semua role). Server tidak melakukan invalidasi token/session saat logout. Kemungkinan token disimpan di localStorage tanpa dihapus dan tidak divalidasi ulang di server-side.

Reschedule Feature (BUG-001, 003). Event handler tombol "Ubah Jadwal" tidak ter-bind dengan benar. Logika pelepasan slot saat cancel juga tidak berjalan, sehingga slot tetap terkunci di database.

Account Seeding (BUG-005, 007). Database seeder tidak berjalan saat deploy sehingga akun default admin tidak terbentuk, dan proses hashing password saat admin membuat akun dokter baru kemungkinan bermasalah.

Export PDF (BUG-008). Library PDF generation (kemungkinan jsPDF/pdfmake) tidak ter-import dengan benar di front-end.

Dari 9 temuan individual, setelah dikelompokkan ternyata hanya ada 4 akar masalah teknis yang perlu diperbaiki tim dev - ini membantu prioritisasi perbaikan jadi lebih efisien.

## Skill yang Didemonstrasikan

Penyusunan test case terstruktur (functional & UAT) untuk sistem multi-role, bug reporting dengan reproduction steps yang jelas dan actionable, root cause analysis untuk mengelompokkan gejala bug jadi akar masalah teknis, prioritization berbasis severity dan priority, serta dokumentasi hasil testing yang bisa dikomunikasikan ke tim non-teknis.

## Catatan

Pengujian ini dilakukan sebagai bagian dari tugas kuliah dan berhenti di tahap pelaporan bug, tidak ada siklus retest/perbaikan karena tugas dianggap selesai setelah tahap ini. Dokumen ini adalah penyusunan ulang dari dokumentasi Excel asli (59 test case + bug report) ke format case study yang lebih ringkas untuk keperluan portofolio.

## Lampiran

Full test case & bug report (Excel): [./docs/JoyDental_TestCase.xlsx](./docs/JoyDental_TestCase.xlsx)