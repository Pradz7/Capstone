# Capstone

> Nama proyek dan deskripsi satu kalimat akan diisi setelah ide dipilih.

## Tim

- Pradnya: Project Manager
- Clarizza Revalentina Setiawan
- Anjelin Ligiana Nainggolan

## Cara kerja tim

### 1. Tugas
- Semua tugas dicatat sebagai **issue** dan muncul di board:
  https://github.com/users/Pradz7/projects/1
- **PM yang membuat dan meng-assign issue.** Anggota mengerjakan issue yang di-assign kepadanya.
- Issue baru masuk **Backlog**. PM memindahkannya ke **Ready** saat siap dikerjakan, dan anggota baru mendapat notifikasi saat di-assign.
- Satu issue sebaiknya selesai dalam beberapa hari. Kalau lebih besar, PM memecahnya dulu.
- Mulai mengerjakan: pindahkan kartu ke **In Progress**.
- Kalau tugas tidak jelas atau terhambat, komentar di issue-nya dan mention PM.
- Alur kolom: Backlog → Ready → In Progress → In review → Done.
- Kolom In review dan Done terisi otomatis saat PR dibuat dan di-merge.

### 2. Branch
- Jangan push langsung ke `main`. Selalu buat branch dari `main`.
- Format nama: `jenis/deskripsi-singkat`
  - `feat/login-page`
  - `fix/camera-crash`
  - `docs/report-outline`
- Branch dihapus otomatis setelah PR di-merge.

### 3. Pull Request
- Setiap PR **harus terhubung ke satu issue**. Tulis `Closes #nomor` di deskripsi PR.
- Saat PR di-merge, issue tertutup otomatis dan kartu pindah ke **Done**.
- Tidak ada issue berarti tidak ada PR. Kalau menemukan pekerjaan baru, minta PM membuatkan issue dulu.
- Judul PR wajib berformat: `jenis: ringkasan huruf kecil`
  - Jenis yang boleh: feat, fix, docs, chore, refactor, test, ci, style, perf
  - Contoh: `feat: add login page`
  - Contoh dengan scope: `fix(api): handle empty response`
- Isi template PR: apa yang berubah dan cara mengetesnya.
- PR kecil lebih baik daripada PR besar.

### 4. Pengecekan otomatis
- **gitleaks**: mencari password atau API key yang ikut ter-commit. Wajib lulus.
- **check-title**: memeriksa format judul PR. Wajib lulus.
- **CodeRabbit**: bot yang mengulas bug dan masalah keamanan. Tidak memblokir merge, tapi baca komentarnya sebelum merge.
- Label (`docs`, `frontend`, `backend`, `ci`) dipasang otomatis dari file yang diubah.

### 5. Review dan merge
- Saat ini PR boleh di-merge setelah pengecekan wajib lulus dan komentar CodeRabbit sudah dibaca.
- Setelah semua anggota bergabung, wajib 1 approval dari teman satu tim.

### 6. Rahasia
- Jangan pernah commit `.env`, API key, token, atau password.
- Pakai file `.env` lokal (masuk `.gitignore`) dan sediakan `.env.example` tanpa nilai asli.
- Kalau terlanjur ter-commit, **segera beri tahu tim** dan ganti key tersebut. Menghapus commit tidak cukup.

### 7. Komunikasi
- Pertanyaan cepat: grup chat.
- Keputusan penting: tulis di issue atau folder `docs/`, supaya tidak hilang di chat.
- Rapat mingguan: (hari dan jam), 30 menit. Bahasan: yang selesai, yang berikutnya, dan yang terhambat.

## Menjalankan proyek
(Diisi setelah stack dipilih.)

## Struktur folder
(Diisi setelah stack dipilih.)

## Jadwal penting
- (Tanggal dari fakultas: proposal, progress, sidang)
