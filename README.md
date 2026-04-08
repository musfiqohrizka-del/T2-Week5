Penjelasan:
1. Penggunaan External CSS
Pada website ini, styling tidak ditulis langsung di dalam file HTML, melainkan menggunakan file CSS terpisah yaitu style.css. File ini dihubungkan melalui tag <link> pada bagian <head>.Selain itu, website ini juga menggunakan framework Bootstrap yang dihubungkan melalui file bootstrap.css.
2. Implementasi Box Model (margin, padding, border)
Website ini menerapkan konsep box model pada beberapa elemen, seperti:
Padding digunakan pada .navbar, .hero, dan .card untuk memberikan jarak antara konten dan batas elemen.Margin digunakan untuk mengatur jarak antar elemen agar tidak terlalu rapat.Border diterapkan pada .card dan .navbar untuk memperjelas batas visual antar komponen.
3. Penggunaan Flexbox / Grid
Website ini menggunakan Flexbox untuk mengatur layout, khususnya pada:
.navbar untuk menyusun logo dan menu secara horizontal
.hero untuk membagi teks dan gambar menjadi dua bagian
.content untuk menampilkan card menu secara sejajar
4. Penggunaan Class dan ID dengan Tepat
Dalam pembuatan website ini digunakan:
Class seperti .navbar, .hero, .card, .footer untuk styling berulang
ID seperti #home, #menu, #promo, #about, dan #contact untuk navigasi scroll
Selain itu, digunakan juga class dari Bootstrap seperti
.container untuk mengatur lebar layout agar rapi dan terpusat
.btn, .btn-primary, .btn-danger, dll → untuk styling tombol
5. Implementasi Hover Effect / Transition
Website ini memiliki efek interaktif untuk meningkatkan pengalaman pengguna, seperti Hover pada menu navigasi (.nav-links a:hover) yang mengubah warna background Hover pada card (.card:hover) yang memberikan efek zoom Button dari Bootstrap juga memiliki efek visual saat di-hover

Screenshot Tampilan
![Home](assets/image/home.png)
![Menu](assets/image/menu.png)
![Promo&About](assets/image/promo&about.png.png)
![Contact](assets/image/contactss.png)
![Screenshot-full](assets/image/fullss.png)