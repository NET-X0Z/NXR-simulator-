# NXR Network Simulator

Simulator jaringan berbasis kota untuk pembelajaran dasar jaringan komputer dan infrastruktur FTTH.

## Arah desain

Pembaruan terbaru menambahkan scene kota 3D prosedural menggunakan Three.js dari CDN: terrain, sungai, jembatan, jaringan jalan, rumah, gedung bertingkat, pepohonan, dan kawasan pusat ISP/POP. Canvas 3D menjadi latar peta, sedangkan node perangkat dan jalur koneksi tetap berupa overlay interaktif. Zoom dan pan peta tetap bekerja melalui kontrol aplikasi; layar sentuh mendukung pinch zoom. Jika Three.js/CDN/WebGL tidak tersedia, aplikasi kembali ke peta CSS 2.5D.

## Arah desain

- Workspace utama berupa kota isometrik bergaya 2.5D.
- Layout horizontal/landscape dengan panel permainan dan monitoring.
- Peta dapat di-zoom menggunakan tombol + / − atau scroll mouse.
- Peta dapat digeser dengan drag pada area kosong.
- Node perangkat dapat dipindahkan dengan drag.
- Pilih perangkat untuk membuka panel konfigurasi.
- Mode kabel memungkinkan pengguna memilih node sumber lalu node tujuan.
- Tampilan responsif untuk desktop dan Android.

## Perangkat yang tersedia

HP, komputer, laptop, printer, router, ONT, OTP/roset, kabel dropcore, ODP, kabel distribusi, ODC, feeder, ODF, OLT, aggregation switch, core router, BNG/BRAS, dan Internet.

## Menjalankan

Karena aplikasi menggunakan HTML, CSS, dan JavaScript native tanpa proses build:

1. Buka repository di GitHub.
2. Aktifkan GitHub Pages dari **Settings → Pages**.
3. Pilih branch `main` dan folder `/(root)`.
4. Simpan, lalu buka URL GitHub Pages yang diberikan GitHub.

Atau unduh repository dan buka `index.html` melalui browser.

## Kontrol

- **Zoom:** tombol + / − atau scroll mouse.
- **Geser peta:** drag area kosong.
- **Pindahkan perangkat:** drag node perangkat.
- **Konfigurasi:** ketuk/klik perangkat.
- **Hubungkan kabel:** pilih **Atur kabel**, pilih perangkat pertama, lalu perangkat tujuan.
- **Tes koneksi:** gunakan tombol **Cek koneksi**.

## Batasan versi

Versi ini adalah prototipe simulasi edukasi sisi browser. Nilai IP, DHCP, VLAN, GPON, redaman, dan status koneksi belum menjalankan protokol jaringan sungguhan dan tidak mengontrol perangkat MikroTik, ONT, OLT, switch, atau router fisik. Pengembangan engine simulasi protokol dapat dilakukan bertahap pada versi berikutnya.

## Teknologi

- HTML5
- CSS3
- JavaScript vanilla
- SVG untuk jalur koneksi jaringan

