# Sagaya Exam — Sistem Ujian Online Berbasis Token

Platform ujian online sekolah berbasis **token unik** dengan akses peserta tanpa login akun rumit, penyimpanan jawaban otomatis (*auto-save*) real-time, timer berbasis server, serta dashboard lengkap untuk Superadmin, Admin Sekolah, Guru, dan Pengawas.

- **Live Demo:** https://sagaya-exam.vercel.app

## Fitur Utama

- **Akses Ujian Berbasis Token (`/ujian`, `/exam`):** Peserta masuk menggunakan token ujian dan identitas kartu, dilengkapi lobi ujian, timer server, dan halaman hasil.
- **Panel Superadmin (`/superadmin`):** Manajemen multi-sekolah, ujian wilayah, kurasi bank soal, broadcast, keamanan sesi, dan audit log.
- **Panel Admin Sekolah (`/admin`):** Pengelolaan tahun ajaran, semester, kelas, mapel, guru, siswa (termasuk impor massal), ruang & sesi ujian, jadwal, cetak kartu, berita acara, dan analitik.
- **Panel Guru (`/guru`):** Bank soal, review soal, jadwal ujian, koreksi esai, analisis butir soal, dan laporan nilai.
- **Panel Pengawas (`/pengawas`):** Precheck ruangan, presensi peserta, monitoring real-time, pencatatan insiden, dan pemulihan sesi (*recovery*).

## Tech Stack

- **Framework:** Next.js (App Router) + React + TypeScript
- **Backend & Database:** Supabase (`@supabase/supabase-js`)
- **UI & Styling:** Tailwind CSS, Lucide Icons

## Memulai Secara Lokal

```bash
npm install
```

Konfigurasikan kredensial Supabase pada file `.env.local`, lalu jalankan:

```bash
npm run dev
```

Buka [http://localhost:3000](http://localhost:3000).

## Skrip Tersedia

| Perintah | Deskripsi |
| :--- | :--- |
| `npm run dev` | Menjalankan server pengembangan Next.js |
| `npm run build` | Membangun aplikasi untuk produksi |
| `npm run start` | Menjalankan server produksi |
| `npm run lint` | Menjalankan pemeriksaan ESLint |
