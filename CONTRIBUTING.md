# Panduan Kontribusi Tim — Antrean Kampus

## Strategi Percabangan dan Aturan Utama
- Tim menggunakan **GitHub Flow** dengan cabang utama `main` yang wajib selalu dalam kondisi siap pakai.
- **Dilarang** melakukan *push* langsung ke `main` setelah *ruleset* `lindungi-main` aktif; seluruh perubahan masuk melalui *Pull Request* (PR) dan minimal 1 persetujuan (*approval*).
- Jangan pernah meng-*commit* rahasia atau kredensial (`.env`, kunci privat `id_ed25519`, `*.pem`, `*.key`, token, atau kata sandi).

## Penamaan Cabang dan Berkas Profil
- Gunakan `<gh>` berupa **username GitHub dalam huruf kecil semua** (bukan nama pengguna Linux `sysadmin`).
- Format nama cabang: `<tipe>/<deskripsi>` (huruf kecil, dipisah tanda hubung `-`, tanpa spasi atau garis bawah), misalnya: `docs/profil-<gh>`.
- Berkas profil setiap anggota diletakkan di: `docs/anggota/<gh>.md`.

## Konvensi Pesan Commit (Conventional Commits)
- Format: `<tipe>(<lingkup opsional>): <deskripsi singkat huruf kecil tanpa titik akhir>`
- Tipe yang digunakan tim: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.
- Contoh:
  - `docs: tambah profil anggota <gh>`
  - `docs(anggota): lengkapi profil <gh>`
