# Design System Gen Abi Global School — v1 TERKUNCI

Dibuat 28 Nov 2026, dari Color Sheet (11 Nov 2026) + wireframe v1.1
+ homepage v1. Semua halaman dan artikel baru wajib mengikuti file ini.
Token siap pakai: `assets/css/tokens.css`.

## 1. Warna — hanya 4 warna logo

| Nama | HEX | Peran |
|---|---|---|
| Biru Langit | #39ABE0 | Aksen, latar lembut, angka / ikon |
| Pink | #E85172 | Aksen, label kategori, harga hemat |
| Kuning | #F9D118 | Aksen, tombol utama, highlight judul |
| Navy | #1A4170 | Primer: teks, top bar, tombol sekunder, footer |

Turunan (dipakai homepage v1):
- Navy gelap `#122F52`, teks redup `#4d6a88`, latar `#EAF5FC`,
  permukaan putih `#ffffff`, garis `#D8E6F0`.

Versi aman untuk teks (dari Color Sheet, karena warna logo asli
gagal kontras untuk teks kecil):
- Biru teks-aman `#28789D` (biru asli #39ABE0 hanya 2,60:1 untuk teks putih)
- Pink teks-aman `#C54561` (pink asli #E85172 hanya 3,59:1, judul besar saja)
- Kuning `#F9D118` JANGAN dipakai sebagai warna teks (1,48:1 di putih).
  Kuning hanya untuk latar tombol / highlight.
- Hanya Navy `#1A4170` yang aman untuk teks isi.

Proporsi: 60 · 20 · 10 · 5 · 5 (dominan latar terang / putih, lalu navy,
lalu biru, pink, kuning sebagai aksen).

**DILARANG: hijau. Hijau bukan warna Gen Abi, dihapus total.**

## 2. Font

- Judul: **Schibsted Grotesk**, tebal, `line-height: 1.1`
  - H1: 32–54 px, H2: 26–38 px, H3 kartu: 22 px
- Isi: **Nunito**, `line-height: 1.55`
  - Isi: 17 px, kecil / catatan: 13–14 px
- Fallback kalau font tidak termuat: `system-ui, sans-serif`.

## 3. Tombol — semua ke WA 0856 2489 3772

Bentuk: pill `border-radius: 999px`, border 2 px navy,
`padding: 12px 20px`, tebal 900, bayangan `0 3px 0 navy`.
Versi kecil: `padding: 9px 16px`, 14 px.

- Utama: latar kuning `#F9D118`, teks navy gelap — "Coba Dulu, Baru Yakin"
- Sekunder: latar navy `#1A4170`, teks putih — "Chat WA"
- Hantu: latar putih, teks navy — tombol sekunder di kartu

Satu halaman boleh punya banyak tombol WA, tapi teks CTA utamanya
tetap sama. Pesan prefilled WA berbeda per program (Playgroup / TK /
Daycare / Holiday Talent Camp), jangan disamakan.

## 4. Kartu & section

- Kartu: latar putih, border 2 px navy, `border-radius: 16px`,
  bayangan `0 6px 0 rgba(26,65,112,.12)`, padding 18–20 px.
- Kartu yang disorot (mis. hasil Age Picker): outline kuning 4 px.
- Label kecil di atas judul (eyebrow): pill navy, teks putih,
  12 px, huruf kapital, `letter-spacing: .06em`.
- Section: `padding: 44px 0`, lebar konten maks 1080 px,
  padding samping 18 px. Mobile-first, 1 kolom di bawah 760 px.
- Jarak antar kartu: 16 px. Jarak antar section sudah di `tokens.css`.

## 5. Komponen yang sudah dikunci

- **Top bar:** navy, teks putih, kuning untuk info diskon.
  Isi: Gelombang II s/d 31 Des 2026, Gegerkalong, WA.
- **Header:** putih, sticky, border bawah 2 px navy. Logo teks "Gen Abi".
- **Age Picker:** tombol pill putih border navy, yang aktif latar kuning.
  Hasilnya di kotak putih border navy, lalu sorot kartu programnya.
- **Harga:** angka besar Schibsted Grotesk 28 px. Harga coret untuk harga sebelum
  diskon, warna redup. Label hemat: pill pink, teks putih.
- **FAQ:** kotak putih border garis, judul tebal, klik untuk buka.
- **Form kunjungan:** hanya 3 field (nama, usia anak, program).
  Pesan WA terisi otomatis, orang tua tinggal kirim.
- **Footer:** navy, teks putih, link kuning.
- **Sticky WA (HP):** bar putih di bawah, border atas 2 px navy,
  2 tombol: kuning + navy.
- **Placeholder:** kotak garis putus-putus, teks `[ FOTO ... ]` /
  `[diisi tim sekolah]` / `PLACEHOLDER`. Jangan tayang sebelum diganti
  foto / testimoni / harga asli. Harga Daycare & Pop Up Class
  tetap "tanya via WA", jangan dikarang.

## 6. Aturan yang dikunci

1. Tanpa hijau, tanpa font di luar Schibsted Grotesk + Nunito.
2. Semua tombol WA ke `wa.me/6285624893772`.
3. Kategori artikel hanya 3: Kegiatan, Parenting, Info PPDB.
4. Foto asli Gen Abi saja, foto utama artikel 16:9 dan < 200 KB.
5. Kalau mau ubah salah satu aturan di atas, ubah file ini dulu,
   baru ubah halamannya — jangan ubah halaman tanpa ubah sistemnya.
