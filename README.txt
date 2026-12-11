PETA DIGITAL SEMENTARA - PT. JATIKALEN INDUSTRI ESTAT NGANJUK

CARA MENJALANKAN
1. Ekstrak ZIP ini.
2. Buka folder versi_sementara_peta_jatikalen di Visual Studio Code.
3. Buka index.html.
4. Klik kanan > Open with Live Server.
5. Browser akan menampilkan polygon dari Koordinat.csv.

FITUR
- Peta jalan OpenStreetMap.
- Peta satelit Esri World Imagery.
- Layer batas kawasan yang bisa dinyalakan/dimatikan dari kontrol kanan atas.
- Zoom dan geser peta.

SUMBER DAN SISTEM KOORDINAT
- Data titik berasal dari Koordinat.csv yang diberikan.
- PDF peta menyebut TM-3 Zona 49.2 dan Datum Geodetik Nasional.
- Untuk pratinjau ini, koordinat diproyeksikan menggunakan definisi DGN95 / Indonesia TM-3 zone 49.2 (EPSG:23836).
- Pastikan sistem datum/proyeksi file SHP final (.prj) cocok sebelum digunakan sebagai data resmi.
- Ini pratinjau visual, bukan pengganti SHP final atau dokumen ukur resmi.

PEMBARUAN DATA
Jika SHP final/revisi diterima:
1. Buka SHP di QGIS.
2. Pastikan CRS sumber sesuai metadata .prj.
3. Export > Save Features As... > GeoJSON.
4. Simpan/replace sebagai data/peta.geojson.
5. Jangan ubah nama file atau lokasi folder agar website tetap bekerja.

CATATAN
- Peta dasar membutuhkan koneksi internet.
- OSM dan Esri memiliki ketentuan atribusi/layanan masing-masing.
- Jangan publikasikan data yang bersifat terbatas tanpa izin.


PEMBARUAN ZOOM
- Zoom maksimum peta dinaikkan sampai level 22.
- Tile dasar memiliki resolusi asli sampai level 19; di atasnya tile diperbesar (overzoom).
- Pengguna tetap dapat memperbesar tampilan, tetapi detail citra tidak bertambah setelah resolusi tile asli habis.


DOKUMEN PDF
- Dokumen PDF disimpan di folder dokumen/peta-kawasan-jatikalen.pdf.
- Tombol "Lihat Dokumen Peta (PDF)" pada website membuka PDF di tab browser baru.
- Saat mengunggah website ke hosting, sertakan folder dokumen beserta seluruh folder project.


HALAMAN DOKUMEN TERPISAH
- Dari halaman peta, tombol "Buka Halaman Dokumen" menuju dokumen.html.
- dokumen.html menampilkan PDF di dalam halaman website, bukan langsung membuka file PDF sebagai alamat halaman.
- Tombol "Kembali ke Peta" mengarahkan pengguna ke index.html.
- Pertahankan folder dokumen/peta-kawasan-jatikalen.pdf agar viewer PDF dapat dimuat.
