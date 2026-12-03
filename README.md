# portfolio

Landing page portofolio aplikasi Iqbal Mantam: 24 aplikasi untuk asesmen psikometri, rekrutmen, analisis data, bisnis, logistik, dan tools kreatif.

Live: https://iqbalmantam.github.io/portfolio/

## Struktur

- `index.html`: halaman tunggal bertema surat jalan, tanpa pustaka luar (CSS dan ikon ditulis langsung di file; hanya font Google dan penghitung kunjungan GoatCounter yang dimuat dari luar). Daftar aplikasi ada di array `appsData`.
- `img/`: gambar tiga karya unggulan di bagian atas halaman (WebP 960x600). Judul dan tautannya ditulis langsung di elemen berkelas `karya` pada `index.html`.
- `demo/rak-view/`, `demo/pic-racking/`, dan `demo/gudang-live/`: contoh untuk perusahaan logistik, **memakai data simulasi** (nama client, brand, PIC, dan lokasi fiktif).
- `og-image.png`: gambar pratinjau (1200x630) saat link dibagikan di WhatsApp, LinkedIn, dan media sosial lain.

## Menambah atau mengubah aplikasi

Edit array `appsData` di `index.html`. Setiap aplikasi punya field:

| Field | Keterangan |
| --- | --- |
| `id` | ID unik berupa string |
| `title`, `desc` | Nama dan deskripsi singkat di kartu |
| `category` | Kategori untuk tab filter (kategori baru otomatis muncul sebagai tab) |
| `url` | Alamat aplikasi |
| `icon` | Nama ikon dari [Lucide](https://lucide.dev/icons), tampil di jendela detail. Ikon baru perlu disalin ke objek `ICONS`; kalau belum ada, dipakai ikon standar |
| `status`, `techStack` | Label status dan daftar teknologi. Status `Demo Tersedia` memunculkan cap "Ada demo" dan ikut dihitung di bagian atas |
| `kegunaan`, `kelebihan`, `kemampuan` | Isi modal detail |

Di tab "Semua" hanya aplikasi dalam `FIRST_IDS` yang tampil sampai tombol "Tampilkan semua" ditekan. Urutan tab diatur di `CATEGORY_ORDER`.

Perubahan yang di-push ke branch `main` otomatis tayang lewat GitHub Pages.
