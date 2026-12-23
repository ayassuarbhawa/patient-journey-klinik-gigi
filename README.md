# Otomasi Patient Journey Klinik Gigi

Final project Purwadhika. Alur pasien klinik gigi dari pertanyaan pertama sampai recall, dijalankan dengan n8n, Supabase (Postgres), Telegram, dan AI Agent.

## Workflow n8n

| File di `n8n-workflows/` | Fungsi |
|---|---|
| Tahap 1 - CS Agent | Tanya jawab, booking, ubah jadwal, dan asisten admin lewat Telegram |
| Tahap 2 - Reminder & No-show | Pengingat H-1 dan 2 jam sebelum jadwal, no-show, sinkron Google Calendar |
| Tahap 3 - Rencana Perawatan & Pembayaran | Form staf, ringkasan AI, persetujuan dokter, pelunasan |
| Tahap 4 - Aftercare, Keluhan & Recall | Check-in setelah tindakan, respons dokter jaga, recall |
| Tahap 5 - Dashboard & Laporan Mingguan | Sinkron ke Google Sheet dan laporan mingguan. Versi draft |
| Tahap 5c - Tambah data baru ke Sheet | Menambah baris baru dari Supabase ke Sheet |
| Infra - Dispatcher & Setup | Antrean kirim Telegram/email, kuitansi PDF, konfigurasi |
| SUB AI Service | Klasifikasi dan ringkasan AI dengan validasi JSON |
| SUB Statistik Booking dari Sheet | Hitung statistik booking untuk asisten admin |
| Error Handler | Catat kegagalan dan kabari admin |

## Cara memakai

1. Import file JSON ke n8n. Semua workflow diimpor dalam keadaan nonaktif.
2. Pilih credential milik sendiri di setiap node yang membutuhkannya.
3. Cari `GANTI_` lalu isi chat ID admin, ID Google Sheet, dan ID folder Drive.
4. Di workflow Infra, isi node `00 | EDIT KONFIGURASI DEMO`, lalu ubah `enabled` menjadi `true`.
5. Pilih ulang sub-workflow dan Error Workflow, karena ID-nya berubah setelah import.

Skema database `pj` (tabel dan fungsi SQL) belum disertakan di repo ini, jadi workflow belum bisa berjalan hanya dari file di sini.

## Keamanan

Repo ini tidak memuat API key, token, atau password. Email, chat ID, alamat server, dan ID Google sudah disamarkan. Simpan rahasia hanya di Credentials n8n.
