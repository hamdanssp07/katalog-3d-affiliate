# Katalog 3D — Template Web Katalog Fashion (Open Source)

Template web katalog produk satu file (`index.html`) dengan tampilan 3D ala
aplikasi toko fashion profesional. Dibuat awalnya untuk katalog OOTD wanita
**dela.annanda** ([pemudasukses.my.id](https://pemudasukses.my.id)), sekarang
dibagikan sebagai open source supaya siapa pun bisa memakai dan mengeditnya
untuk toko/affiliate mereka sendiri.

Tidak butuh framework, tidak butuh build, tidak butuh server berbayar.
Satu file HTML + CSS + JavaScript murni. Tinggal edit daftar produknya,
upload, selesai.

## Fitur

- **Panggung 3D hero** — foto produk berganti otomatis, berlapis parallax
  mengikuti mouse, sentuhan, dan kemiringan HP. Produk unggulan (`hot`)
  ditandai "★ favorit hari ini".
- **Showcase putar 3D** — carousel melingkar perspektif, geser kiri-kanan
  untuk memutar koleksi.
- **Katalog produk** — kartu tilt 3D, pencarian, filter kategori
  (Dress / Gamis / Atasan / Bawahan / Oneset / Couple), sortir harga.
- **Popup detail produk** — foto full utuh, cubit untuk zoom in/out,
  geser saat zoom, geser kiri-kanan untuk memutar 360°, tombol −/360°/+,
  penjelasan ringkas, tombol beli selalu terlihat.
- **Watermark brand** di tengah semua foto (panggung, showcase, katalog,
  popup) — personal branding sekaligus pelindung dari pencurian foto.
- **Label bubble lucu** kecil di foto, tidak menutupi model/produk.
- **Strip media sosial** berikon (TikTok, Instagram, Threads, Pinterest,
  Shopee) di bawah hero dan footer, bisa diklik.
- **Efek scroll 3D** — kedalaman, parallax, dan glare mengikuti scroll.
- **Mobile-first** — dirancang dan diuji di layar HP (390×844), mode
  terang/gelap mengikuti sistem, navigasi pill melayang di bawah.
- **Bagian "Cara Beli"** tiga langkah untuk pengunjung baru.

## Cara Pakai Cepat

1. Unduh/clone repo ini.
2. Buka `index.html` di browser — langsung jalan, produk contoh memakai
   gambar placeholder dari picsum.photos.
3. Edit blok `PRODUCTS` (lihat di bawah) dengan produkmu.
4. Ganti nama brand `namatoko` dengan namamu (cari-ganti di seluruh file).
5. Deploy gratis (lihat bagian Deploy). Selesai.

## Cara Edit Produk

Semua data produk ada di satu tempat: blok `PRODUCTS` di dalam `<script>`
di `index.html`. Cari komentar `DATA KATALOG`. Satu produk = satu objek:

```js
{ img:"assets/nama-foto.jpg",        // foto produk (taruh di folder assets/)
  name:"Nama Produk",                // nama tampil
  cat:"motif",                       // gaya: "polos" | "motif"
  group:"dress",                     // kategori: dress|gamis|atasan|bawahan|oneset|couple
  kind:"Dress Korea",                // label jenis tampil
  price:99000,                       // harga rupiah (angka, tanpa titik)
  note:"",                           // catatan harga, boleh kosong, mis. "harga voucher"
  desc:"Deskripsi singkat produk.",  // 1-2 kalimat
  tag:"Pilihan hari ini",            // label bubble kecil di foto
  hot:true,                          // opsional: tandai unggulan/favorit
  url:"https://...",                 // link beli / link affiliate kamu
  alt:"Deskripsi foto untuk aksesibilitas" }
```

- Tambah produk: salin satu objek, tempel, ubah isinya. Jumlah produk
  bebas, tidak harus 8.
- Foto: taruh file gambar di folder `assets/` lalu tulis
  `img:"assets/nama-foto.jpg"`, atau pakai URL gambar langsung
  (`img:"https://..."`). Rasio portrait 4:5 (mis. 1080×1350) paling pas.
- Kartu katalog, showcase 3D, pencarian, filter, popup, dan tombol beli
  otomatis menyesuaikan begitu `PRODUCTS` diubah.
- Hero otomatis memakai produk yang sama (`HERO_ITEMS = PRODUCTS.slice()`).
  Mau hero beda urutan/isi? Ganti baris itu dengan daftar objek sendiri
  (format sama, minimal `img`, `name`, `cat`, `price`, `alt`).

## Ganti Brand, Warna, dan Media Sosial

- **Nama brand:** cari-ganti (`Ctrl+H`) semua kata `namatoko` di
  `index.html` dengan nama tokomu. Itu sekaligus mengganti judul halaman,
  watermark, dan username media sosial.
- **Link media sosial:** cari `tiktok.com/@namatoko`,
  `instagram.com/namatoko`, `threads.net/@namatoko`,
  `pinterest.com/namatoko` lalu sesuaikan username-nya.
- **Warna:** semua warna ada di variabel CSS `:root` di bagian atas
  `<style>`. Yang paling berpengaruh:
  - `--bg` warna latar, `--card` warna kartu, `--ink` warna teks,
  - `--accent` warna aksen utama (tombol/label), `--accent-deep` variannya.
  Ada juga blok `@media (prefers-color-scheme:dark)` untuk mode gelap.
- **Font:** dimuat dari Google Fonts (Archivo, Baloo 2, Manrope). Ganti
  link `<link href="https://fonts.googleapis.com/...">` dan nama
  `font-family` di CSS bila mau font lain.

## Watermark

Watermark nama brand tampil di tengah semua foto produk sebagai overlay
teks semi-transparan yang terbaca jelas tapi elegan. Tujuannya personal
branding dan membuat foto hasil kerja kerasmu sulit dicuri/dipakai ulang
orang lain tanpa ketahuan. Teksnya mengikuti nama brand (`namatoko`),
jadi otomatis berubah saat kamu ganti brand. Jangan dihilangkan kalau
foto-fotomu hasil produksi sendiri.

## Deploy Gratis

### Pilihan A — Cloudflare Pages (dipakai versi aslinya)

1. Daftar akun gratis di [dash.cloudflare.com](https://dash.cloudflare.com).
2. Menu **Workers & Pages → Create → Pages → Upload assets**.
3. Beri nama proyek, upload `index.html` (dan folder `assets/` bila ada),
   klik **Deploy**.
4. Web hidup di `https://namaproyek.pages.dev` — gratis, tanpa kedaluwarsa
   bulanan.
5. Punya domain sendiri? Di proyek Pages → **Custom domains → Set up a
   domain**, ikuti petunjuk mengganti nameserver domainmu ke Cloudflare.
   SSL otomatis aktif.
6. Update katalog: edit `PRODUCTS`, lalu **Create deployment** dan upload
   ulang file-nya.

### Pilihan B — GitHub Pages

1. Buat repo baru di GitHub, upload isi folder ini (`index.html`,
   `assets/`, dll.) ke branch `main`.
2. **Settings → Pages → Source: Deploy from a branch → main / (root)**.
3. Web hidup di `https://username.github.io/namarepo/`.
4. Update katalog: edit file, commit, push — otomatis terbit ulang.

## Struktur File

```
katalog-3d-open-source/
├── index.html      ← seluruh web (HTML + CSS + JS + data produk)
├── assets/         ← taruh foto produkmu di sini
├── README.md       ← dokumen ini
├── LICENSE         ← lisensi MIT
└── .gitignore
```

## Catatan

- Produk contoh di template memakai gambar placeholder picsum.photos dan
  link beli `#`. Ganti semuanya dengan produk dan link aslimu sebelum
  dipublikasikan.
- Harga yang tampil adalah harga saat kamu mengedit; sesuaikan bila
  marketplace mengubah promo/voucher.
- Bila memakai link affiliate, cantumkan keterangan komisi seperti contoh
  di footer template — transparansi itu wajib dan membangun kepercayaan.

## Lisensi

MIT — bebas dipakai, diubah, dan dibagikan, termasuk untuk keperluan
komersial, selama pemberitahuan hak cipta tetap dicantumkan. Lihat
[LICENSE](LICENSE).

Dibuat oleh **Hamdan** — dari katalog dela.annanda untuk komunitas.
Kalau template ini membantumu, bintang (⭐) di repo sangat dihargai.

## Donasi

Template ini gratis dan open source. Kalau terbantu dan mau traktir kopi, boleh scan QRIS ini. Terima kasih!

![Donasi QRIS](https://pemudasukses.my.id/assets/donasi-qris.jpg)
