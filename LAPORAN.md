# LAPORAN TUGAS #1 — Website Personal dengan HTML & CSS

**Nama:** Yoga Putra Aditama  
**NIM:** *L200240184*  
**Kelas:** *(C)*  
**Mata Kuliah:** Pemrograman Web  

---

## 1. Deskripsi Proyek

### Tujuan
Membangun website personal statis menggunakan HTML dan CSS yang responsif, menarik, dan memenuhi standar kualitas web modern. Website ini berfungsi sebagai portofolio digital untuk menampilkan identitas, pengalaman, dan proyek yang telah dikerjakan.

### Fitur Utama
- **Dark/Light Mode Toggle** — pengguna dapat beralih antara tema gelap dan terang, preferensi disimpan di `localStorage`
- **Navigasi Responsif** — menu fullscreen overlay di mobile, horizontal di desktop
- **Halaman Beranda** — perkenalan, foto profil, statistik, dan pengalaman kerja (timeline)
- **Halaman Portofolio** — galeri proyek dengan filter kategori (Web App, Landing Page, UI/UX, Open Source)
- **Halaman Kontak** — informasi kontak lengkap, tautan media sosial, dan formulir pengiriman pesan
- **Animasi CSS** — efek fade-up saat halaman dimuat, hover effects, dan pulse animation
- **Favicon Kustom** — ikon tab browser dengan inisial "Y" berwarna emas

### Teknologi yang Digunakan
| Teknologi | Keterangan |
|-----------|------------|
| HTML5 Semantik | Struktur halaman dengan tag `header`, `nav`, `main`, `section`, `article`, `footer` |
| CSS3 Eksternal | Flexbox, Grid, CSS Variables, Media Queries, Animasi |
| Google Fonts | Playfair Display (display) + DM Sans (body) |
| Font Awesome 6 | Ikon navigasi, kontak, dan skill |
| JavaScript Vanilla | Toggle tema, toggle navigasi mobile, validasi form |

---

## 2. Struktur Folder dan File

```
/
├── index.html          # Halaman Utama (Beranda)
├── portfolio.html      # Halaman Portofolio
├── contact.html        # Halaman Kontak
├── style.css           # CSS Eksternal (satu file untuk semua halaman)
├── favicon.ico         # Ikon tab browser
├── favicon.svg         # Ikon tab browser (format SVG)
├── kartun.jpg          # Foto profil (hero section)
├── Ekomer.jpg          # Gambar proyek E-Commerce
├── Analisis.jpg        # Gambar proyek Analytics Dashboard
├── Task.jpg            # Gambar proyek Task Manager
└── LAPORAN.md          # File laporan ini
```

---

## 3. Link Website

> 🌐 **Link Website:** [https://username.github.io/nama-repo](https://username.github.io/nama-repo)
> 
> *(Ganti dengan link GitHub Pages / Netlify / Vercel milikmu)*

---

## 4. Bukti Konfigurasi SSH

Perintah yang dijalankan:
```bash
ssh -T git@github.com
```

**Hasil output:**
```
You've successfully authenticated, but GitHub does not provide shell access.
```

> 📸 **Screenshot bukti SSH:**

![Bukti SSH](SSH.png)


## 5. Validasi W3C

### HTML Validator 
**Hasil:** ✅ No errors or warnings

![Validasi HTML portfolio](ValidasiHTML.png)

### CSS Validator — `style.css`
> 🌐 Dicek di: https://jigsaw.w3.org/css-validator/

**Hasil:** ✅ No errors found

![Validasi CSS](ValidasiCSS.png)

*(Ganti semua placeholder screenshot di atas dengan tangkapan layar hasil validasi asli)*

---

## 6. Lighthouse Score (Bonus)

| Kategori | Skor |
|----------|------|
| Performance | *(95)* |
| Accessibility | *(99)* |
| Best Practices | *(100)* |
| SEO | *(100)* |

![Lighthouse Score](lighthouse.png)


---

## 7. Catatan Pengembangan

### Tantangan yang Dihadapi
- Membuat navigasi mobile yang tidak menutupi konten halaman — diselesaikan dengan pendekatan fullscreen overlay menggunakan `opacity` dan `visibility` CSS
- Menghilangkan semua inline style agar memenuhi syarat tugas — semua dipindahkan ke class CSS di `style.css`

### Fitur Tambahan (di luar syarat minimum)
- Dark/Light mode dengan penyimpanan preferensi via `localStorage`
- Animasi fade-up pada hero section dengan staggered delay
- Timeline pengalaman kerja dengan garis vertikal gradient
- Filter kategori pada halaman portofolio
- Status ketersediaan dengan animasi pulse hijau di halaman kontak




