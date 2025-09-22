
# Instagram Profile Clone

Proyek ini adalah halaman web statis yang meniru tampilan profil Instagram menggunakan **HTML**, **Tailwind CSS**, dan **Bootstrap 5**.

---

## 🚀 Teknologi

* **Tailwind CSS (CDN)**
  Utility-first framework, styling langsung via class.

  ```html
  <script src="https://cdn.tailwindcss.com"></script>
  ```

* **Bootstrap 5 (CDN)**
  Framework CSS dengan komponen siap pakai.

  ```html
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  ```

---

## 🎨 Fitur

* Layout Profil (foto, username, bio, statistik).
* Grid Postingan responsif (1–4 kolom).
* Efek hover sederhana pada gambar.
* Tombol interaksi (Follow / Edit / Message).
* Responsif di semua ukuran layar.

---

## 📱 Responsifitas

* **Tailwind** → menggunakan `sm:`, `md:`, `lg:` untuk breakpoint.
* **Bootstrap** → menggunakan grid system (`col-`, `col-md-`, `col-lg-`).

---

## 📘 Penjelasan Bootstrap

**1. Mengapa memilih konfigurasi col- tertentu untuk tiap breakpoint?**
Agar layout postingan tetap proporsional di berbagai perangkat:

* Mobile → `col-12` (1 kolom penuh).
* Tablet → `col-sm-6 col-md-4` (2–3 kolom).
* Desktop → `col-lg-3` (4 kolom).
  Konfigurasi ini menjaga foto terlihat seimbang tanpa ada ruang kosong yang aneh.

**2. Bagaimana memastikan tombol Follow/Edit Profile tetap mudah dijangkau di mobile?**
Dengan memanfaatkan class `order-*` dan utilitas margin/padding.

* Di mobile → tombol muncul di atas username agar langsung terlihat dan mudah ditekan.
* Di desktop → tombol dipindah ke kanan dengan `order-sm-2`, menjaga konsistensi UI seperti Instagram asli.

**3. Jika postingan bertambah jadi 50, apa potensi masalah dan solusi grid?**
Potensi masalah: halaman terlalu panjang dan berat untuk di-load sekaligus.
Solusi:

* Tetap pakai grid Bootstrap (otomatis wrap ke baris berikutnya).
* Tambahkan **pagination**, **lazy loading**, atau **infinite scroll** untuk mengurangi beban render.

---

## 📗 Penjelasan Tailwind

**1. Keputusan grid-cols/gap di tiap breakpoint, kenapa begitu?**

* `grid-cols-1` di mobile → agar foto tampil besar dan jelas.
* `sm:grid-cols-2` → tablet cukup ruang untuk 2 kolom.
* `md:grid-cols-3` → layout rapi di tablet landscape.
* `lg:grid-cols-4` → desktop lebih lebar, 4 kolom terlihat seimbang.
* `gap-4` → jarak antar gambar konsisten di semua layar.

**2. Bagaimana memanfaatkan utility responsive Tailwind di mobile?**
Dengan menambahkan prefix:

* `sm:`, `md:`, `lg:` untuk mengatur grid.
* `order-1`, `order-2` untuk memindah posisi tombol antara mobile dan desktop.
  Hal ini membuat layout lebih fleksibel tanpa menulis CSS manual.

**3. Trade-off antara memakai banyak utility classes vs membuat component CSS sendiri**

* **Banyak utility classes**: cepat, konsisten, langsung di HTML. Cocok untuk prototyping atau project kecil.
* **Custom component CSS**: lebih rapi untuk project besar, mengurangi repetisi class panjang di HTML.
  Trade-off-nya ada di **kecepatan vs keteraturan kode**.


