# ARSA ATELIER — Web Profile Arsitektur & Interior Design-Build

Paket siap *deploy* untuk **GitHub Pages** dan terintegrasi langsung dengan **Pages CMS** (`.pages.yml`) tanpa memerlukan server atau *build step*.

## Struktur Repositori

```text
├── .nojekyll               # Menonaktifkan Jekyll agar file & aset dibaca langsung
├── .pages.yml              # Skema editor visual Pages CMS
├── index.html              # Halaman utama (memuat konten dinamis dari folder content/)
├── assets/
│   └── images/             # Foto arsitektur & portofolio (dikelola via Media Pages CMS)
└── content/
    ├── site.json           # Nama brand, hero, manifesto, nomor WhatsApp & footer
    ├── portfolio.json      # Daftar karya portofolio & studi kasus
    ├── ai_dossier.json     # 5 kajian teknis "Melampaui AI"
    ├── process.json        # 6 tahapan metodologi & 4 divisi ahli
    └── estimator.json      # Tarif dasar simulasi RAB per m² (Rupiah)
```

## Langkah 1: Upload ke GitHub & Aktifkan GitHub Pages

1. Buat repositori baru di GitHub (misalnya `studio-arsitektur`).
2. Ekstrak seluruh isi arsip ini dan unggah (*push* atau *upload files*) ke branch `main` di root repositori (pastikan `.pages.yml`, `.nojekyll`, `index.html`, folder `assets/`, dan folder `content/` berada di tingkat teratas).
3. Buka **Settings → Pages** pada repositori GitHub Anda.
4. Pada bagian **Build and deployment**, pilih:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` dan folder `/ (root)`
5. Klik **Save**. Dalam 1–2 menit, situs Anda aktif di `https://<username>.github.io/<nama-repo>/`.

## Langkah 2: Hubungkan ke Pages CMS

1. Buka [app.pagescms.org](https://app.pagescms.org) dan masuk menggunakan akun GitHub Anda.
2. Pilih repositori yang baru saja dibuat. Pages CMS akan otomatis membaca file `.pages.yml`.
3. Anda langsung dapat mengubah seluruh konten melalui menu sidebar tanpa menyentuh kode:
   - **Identitas & Beranda:** Ubah nama studio asli, foto hero, teks manifesto, serta **Nomor WhatsApp** (format `628xxx`) agar tombol kirim brief terhubung langsung ke WhatsApp Anda.
   - **Portofolio Karya:** Tambah/edit proyek dan unggah foto baru langsung ke `assets/images/`.
   - **Kajian Melampaui AI:** Sesuaikan narasi edukasi AI vs Profesional.
   - **Metodologi & Divisi Ahli:** Ubah tahapan kerja dan struktur tim.
   - **Tarif Simulasi RAB:** Perbarui harga per m² kapan saja mengikuti harga material terbaru.

## Opsional: Domain Kustom

Jika ingin menggunakan domain sendiri (mis. `studioanda.com`):
1. Tambahkan file bernama `CNAME` di root repositori berisi nama domain Anda, atau isi langsung di **Settings → Pages → Custom domain**.
2. Arahkan DNS `A Record` ke IP GitHub Pages (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) dan `CNAME` `www` ke `<username>.github.io`, lalu aktifkan **Enforce HTTPS**.
