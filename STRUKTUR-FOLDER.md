# Struktur Folder — Website Gen Abi Global School

Diputuskan 28 Nov 2026: struktur folder dulu, sebelum design system.
Homepage v1 (`index.html`) BELUM diupload ke repo ini — tetap di workspace
sampai Rijalul bilang "lanjut".

```
gen-abi-global-school/
├── README.md              # sudah ada (Initial commit)
├── STRUKTUR-FOLDER.md     # file ini — peta folder
├── index.html             # NANTI: homepage v1 (belum diupload)
├── artikel/               # 3-4 artikel baru per minggu
│   ├── README.md
│   └── _template.md       # cetakan artikel (TERKUNCI)
├── program/               # 4 program: Playgroup, TK, Daycare, Pop Up Class
│   └── README.md
├── event/                 # Holiday Talent Camp & event lain
│   └── README.md
└── assets/
    ├── images/            # foto asli Gen Abi saja, < 200 KB per file
    │   └── README.md
    ├── css/               # NANTI: kalau CSS homepage dipecah dari index.html
    │   └── README.md
    └── js/                # NANTI: kalau JS homepage dipecah dari index.html
        └── README.md
```

## Aturan

1. Satu artikel = satu file di `artikel/`, slug `/artikel/judul-artikel`.
   Artikel terbaru selalu paling atas di halaman daftar artikel.
2. Kategori artikel hanya 3 (jangan tambah baru): Kegiatan, Parenting, Info PPDB.
3. Foto asli saja, jangan foto stok generik. Satu foto utama per artikel,
   rasio 16:9, di bawah 200 KB.
4. Warna hanya 4 warna logo: #39ABE0, #E85172, #F9D118, #1A4170. Tanpa hijau.
5. Semua tombol WA ke 0856 2489 3772 (wa.me/6285624893772).
6. Jangan buat folder baru tanpa alasan — kalau ragu, tanya dulu.
