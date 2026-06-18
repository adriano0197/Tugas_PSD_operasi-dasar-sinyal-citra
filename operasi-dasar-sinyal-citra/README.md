# Eksperimen Operasi Dasar pada Sinyal dan Citra

**Nama:** [Isi Nama Kamu]
**NIM:** [Isi NIM Kamu]
**Mata Kuliah:** Pengolahan Sinyal Digital

## Deskripsi Singkat
Proyek ini berisi implementasi berbasis Python untuk melakukan operasi dasar pada Sinyal 1D (sinusoidal & diskrit) dan Citra 2D (RGB). Tujuan utama proyek ini adalah membuktikan secara matematis dan visual mengenai efek penjumlahan, penggeseran (shift), amplifikasi, serta menguji sifat linieritas suatu sistem (homogenitas dan additivitas) yang mendasari prinsip superposisi.

## Library yang Digunakan
* `numpy`: Untuk manipulasi dan perhitungan matriks/array.
* `matplotlib.pyplot`: Untuk memvisualisasikan grafik diskrit 1D dan gambar 2D.
* `cv2` (OpenCV): Untuk membaca, meresize, menormalisasi, dan mentransformasi citra.
* `urllib.request`: Untuk mengunduh gambar sampel langsung dari repositori internet.

## Cara Menjalankan Notebook
1. Pastikan Anda memiliki environment Python yang telah terinstall library yang disebutkan di atas (atau gunakan Google Colab).
2. Clone repository ini ke komputer lokal.
3. Buka file `notebook/operasi_sinyal_citra.ipynb` menggunakan Jupyter Notebook atau Google Colab.
4. Klik **Run All** (atau jalankan *cell* secara berurutan dari atas ke bawah) untuk mengeksekusi kode dan melihat visualisasi sinyal serta citra.

## Struktur Folder Project
operasi-dasar-sinyal-citra/
├── notebook/
│   └── operasi_sinyal_citra.ipynb
├── images/
│   ├── butterfly.jpg (diunduh via script)
│   └── baboon.jpg (diunduh via script)
├── report/
│   └── laporan.pdf
├── README.md
└── requirements.txt

## Ringkasan Hasil Eksperimen
* **Sinyal 1D:** Penjumlahan mengubah offset DC sinyal, penggeseran menyebabkan delay/advance pada domain waktu, dan amplifikasi mengatur level gain/pelemahan sinyal.
* **Citra 2D:** Menjumlahkan citra memerlukan ukuran matriks yang sama. Normalisasi lebih aman dibandingkan *clipping* untuk mempertahankan detail citra. Operasi alpha > 1 meningkatkan brightness, sedangkan translasi mengubah posisi objek dan menyisakan piksel kosong.
* **Sistem Linier:** Telah dibuktikan bahwa sistem $T(x) = 2x$ memenuhi aturan homogenitas dan additivitas (Linier), sedangkan sistem pemangkat $T(x) = x^2$ gagal memenuhinya (Non-Linier).

## Kesimpulan
Pemahaman mengenai operasi dasar (penjumlahan, amplifikasi, penggeseran) adalah fundamental mutlak dalam Pengolahan Sinyal Digital. Operasi ini tidak hanya memodifikasi bentuk fisik sinyal, tetapi juga menjadi syarat berlakunya hukum sistem linier dan prinsip superposisi yang digunakan di industri nyata seperti *image blending*, sensor *fusion*, dan sistem augmentasi AI.