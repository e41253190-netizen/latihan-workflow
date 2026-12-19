\# Panduan Kontribusi



Terima kasih sudah ingin berkontribusi! Ikuti panduan berikut agar kolaborasi tetap rapi.



\## 1. Standar Penamaan Branch

Gunakan format `<type>/<deskripsi-singkat>`:

\- `feature/<tiket>-<nama>`: Penambahan fitur baru (contoh: `feature/101-hello-world`)

\- `fix/<deskripsi>`: Perbaikan bug (contoh: `fix/product-detail-price`)

\- `docs/<deskripsi>`: Pembaruan dokumentasi (contoh: `docs/api-reference`)

\- `hotfix/<deskripsi>`: Perbaikan darurat di produksi

\- `refactor/<deskripsi>`: Perbaikan struktur kode tanpa mengubah fitur

\- `test/<deskripsi>`: Penambahan atau perbaikan pengujian



\## 2. Standar Pesan Commit (Conventional Commits)

Gunakan format `<type>(<scope>): <deskripsi singkat>`:

\- `feat(scope)`: Fitur baru

\- `fix(scope)`: Perbaikan bug

\- `docs(scope)`: Perubahan dokumentasi

\- `style(scope)`: Format kode (spasi, titik koma, dll.)

\- `refactor(scope)`: Perubahan kode tanpa mengubah fungsi

\- `test(scope)`: Menambah atau memperbaiki test

\- `chore(scope)`: Pembaruan konfigurasi atau dependensi



\## 3. Alur Kerja (GitHub Workflow)

1\. Pastikan branch `main` selalu terbaru (`git pull origin main`).

2\. Buat branch baru dari `main` sesuai jenis pekerjaan.

3\. Lakukan perubahan dan commit dengan pesan yang jelas.

4\. Push branch ke GitHub (`git push -u origin <nama-branch>`).

5\. Buat \*\*Pull Request (PR)\*\* dengan mengisi deskripsi dan checklist yang tersedia.

6\. Lakukan review, lalu gabungkan dengan metode \*\*Squash and merge\*\*.

7\. Hapus branch yang sudah di-merge.

