# Rencana eksekusi — Persetujuan TnC & Kebijakan Privasi (UU PDP 27/2022)

Tujuan: saat orang membuat profil di Kolavo, ada persetujuan eksplisit atas
Ketentuan Layanan + Kebijakan Privasi, dan naskah keduanya tersedia di dalam
prototipe. Disusun jadi 7 prompt yang **dieksekusi berurutan**, masing-masing
menyentuh berkas yang berbeda supaya tidak tumpang tindih.

> Catatan: naskah di bawah adalah rancangan produk, bukan nasihat hukum.
> Sebelum dipakai di produksi, mintakan tinjauan penasihat hukum.

---

## P0 — Aturan main (berlaku untuk semua prompt di bawah, jangan diulang)

Tempel blok ini sekali di awal sesi, lalu tiap prompt cukup dikirim isinya saja.

```
Konteks tetap untuk seluruh sesi ini:
- Sunting HANYA modul di Redesign/src/ lewat kit/edit.py. Jangan baca atau sunting
  ReDesign_Kolavo_3.html.
- Selesai menyunting: python3 Redesign/kit/bundle.py, lalu kit/audit.py, lalu
  kit/peta.py untuk memastikan jumlah layar/bagian tidak berubah. Baru publish
  Artifact dari berkas lokal apa adanya.
- Pakai token & komponen yang sudah ada (REFERENCE.md). Dark mode lewat token,
  tidak ada warna harfiah di blok tema.
- Bahasa Indonesia sehari-hari, bukan bahasa hukum kaku. Kalimat pendek.
- Jangan pakai kata "Gratis". Harga masih XXXX.
- Jangan screenshot kecuali diminta; verifikasi lewat audit.py + javascript_tool.
```

Anchor yang sudah dipastikan ada (hemat pencarian saat eksekusi):

| Yang dicari | Ada di |
|---|---|
| Form lengkapi profil, blok `#galat`, tombol `#kirim` | `src/30-layer-scrLengkapi.html` (baris ~215–222) |
| Validasi `#kirim` + `periksa()` + reset `.f.salah` | `src/50-js-runtime-router.html` (~311–340) |
| Markup modal masuk `.lgn-trust` berisi tautan "Kebijakan Privasi · Ketentuan Layanan" | **ekor `src/50-js-pemilih-lokasi.html`** (~baris 137–141), bukan di `50-js-modal-masuk.html` |
| Pola gerbang persetujuan (area bergulir + centang aktif setelah digulir) | `src/50-js-onboarding.html` (~176–183), CSS `.ob-gulir` `.ob-setuju` `.ob-kaki` di `src/10-styles.html` (~1293) |
| Pop up baca-saja tanpa stepper | `window.KolavoBukaPeraturan` di `src/50-js-onboarding.html` (~330) |
| Footer dengan `<span>Privasi</span>` (belum bisa diklik) | `src/40-footer.html` |

---

# GELOMBANG A — inti permintaan · SUDAH DIEKSEKUSI 22 Sep 2026

P1–P3 sudah jalan dan terbit ke Artifact (Versi 77). Catatan hasilnya ada di
`REFERENCE.md` bagian "PDP1–PDP3". Prompt di bawah dibiarkan apa adanya sebagai
catatan apa yang diminta.

## P1 — Naskah TnC & Kebijakan Privasi (data saja, tanpa UI)

```
Bikin modul baru src/50-js-legal.html berisi SATU blok <script> dengan
window.KolavoLegal = { versi:'1.0', berlaku:'<tanggal hari ini>', tnc:'…', privasi:'…' }.
Daftarkan berkasnya di src/manifest.txt tepat SEBELUM 50-js-onboarding.html.
Belum ada UI apa pun di prompt ini — cuma teks.

Format teks sama persis dengan peraturan komunitas di 50-js-onboarding.html:
satu string, baris judul diawali '# ', sisanya paragraf, dipisah '\n'.

Isi KETENTUAN LAYANAN — 11 bagian, tiap bagian 2–4 kalimat:
1. Tentang Kolavo — basecamp digital komunitas; Kolavo penyedia alat, komunitas
   tetap milik dan tanggung jawab pengurusnya.
2. Siapa yang boleh pakai — minimal 18 tahun; di bawah itu perlu persetujuan
   orang tua/wali; pengurus bertanggung jawab atas komunitas yang dibuatnya.
3. Akun — dibuat lewat Google; satu orang satu akun; data identitas harus benar;
   keamanan akun tanggung jawab pemilik.
4. Peran pengurus dan anggota — pengurus menyetujui/menolak anggota, melihat
   jawaban pendaftar, mengelola halaman; anggota mengendalikan apa yang dibagikan.
5. Aturan pemakaian — larangan: identitas palsu, memanen data anggota, spam dan
   jualan tanpa izin, konten melanggar hukum, mengotomasi/scraping platform.
6. Konten yang kamu unggah — tetap milikmu; kamu memberi Kolavo izin terbatas
   untuk menyimpan dan menampilkannya demi menjalankan layanan.
7. Langganan dan pembayaran — sebutkan bahwa paket dan harga diumumkan terpisah
   dan berlaku sejak disepakati; JANGAN sebut angka dan JANGAN tulis "gratis".
8. Penangguhan dan penghentian — kapan akun/halaman bisa ditangguhkan, dan hak
   pengguna menutup akunnya sendiri kapan saja.
9. Ketersediaan layanan — prototipe/layanan bisa berubah, ada pemeliharaan,
   tidak ada jaminan tanpa gangguan.
10. Batas tanggung jawab — Kolavo tidak bertanggung jawab atas perbuatan antar
    anggota di luar platform; tanggung jawab dibatasi sejauh diizinkan hukum.
11. Hukum yang berlaku & perubahan ketentuan — hukum Indonesia; perubahan
    diberitahukan 14 hari sebelum berlaku lewat email dan notifikasi di aplikasi.

Isi KEBIJAKAN PRIVASI — 12 bagian, wajib memenuhi Pasal 21 UU PDP 27/2022
(sebelum meminta persetujuan, subjek data harus diberi tahu poin-poin ini):
1. Siapa yang mengelola datamu — Kolavo sebagai Pengendali Data Pribadi, alamat
   dan kontak narahubung perlindungan data (email placeholder privasi@kolavo.app).
2. Data apa yang kami kumpulkan — (a) dari Google: nama, email, foto profil;
   (b) yang kamu isi: nomor WhatsApp, tanggal lahir, domisili, pekerjaan/keahlian,
   perkenalan singkat, akun media sosial, jawaban pertanyaan pendaftaran;
   (c) otomatis: waktu akses, perangkat, alamat IP untuk keamanan.
   Tegaskan Kolavo tidak meminta data pribadi spesifik (kesehatan, biometrik,
   keuangan, agama, orientasi seksual, catatan kriminal) dan jangan mengisinya.
3. Untuk apa datanya dipakai, per tujuan — verifikasi identitas anggota,
   menampilkan profil ke sesama anggota, membantu pengurus meninjau pendaftar,
   statistik persebaran anggota (agregat), keamanan platform.
4. Dasar hukum tiap tujuan — persetujuan untuk profil dan berbagi ke komunitas;
   pelaksanaan perjanjian untuk akun dan langganan; kepentingan sah untuk
   keamanan dan pencegahan penyalahgunaan.
5. Siapa yang bisa melihat datamu — matriks singkat: pengurus komunitas yang
   kamu daftari, sesama anggota komunitas itu, publik (hanya nama komunitas dan
   info yang memang dipublikasikan pengurus), penyedia infrastruktur.
   Nomor WhatsApp hanya terbuka lewat persetujuan dua arah "kenalan".
6. Pengurus komunitas sebagai pengendali bersama — jelaskan bahwa pengurus juga
   memproses data anggotanya, dan pembagian tanggung jawabnya.
7. Penyedia pihak ketiga — autentikasi Google, hosting dan penyimpanan; sebutkan
   kemungkinan transfer ke luar negeri dan perlindungan yang setara (Pasal 56).
8. Berapa lama disimpan — selama akun aktif; 30 hari setelah permintaan hapus;
   data yang wajib disimpan untuk kewajiban hukum disebut terpisah.
9. Hak kamu atas datamu (Pasal 5–15) — daftar lengkap: informasi, akses, koreksi,
   penghapusan, penarikan persetujuan, pembatasan pemrosesan, keberatan atas
   keputusan otomatis, portabilitas, dan ganti rugi. Sebut cara memakainya
   (menu Akun › Data & privasi, atau email) dan tenggat jawaban 3x24 jam.
10. Data anak — jika di bawah 18 tahun, persetujuan orang tua/wali diperlukan.
11. Keamanan dan kebocoran — enkripsi saat transit dan disimpan, akses terbatas;
    kalau terjadi kebocoran, pemberitahuan ke subjek data dan lembaga dalam
    3x24 jam (Pasal 46).
12. Perubahan kebijakan dan cara menghubungi kami.

Verifikasi: bundle.py + audit.py, pastikan peta.py masih menampilkan jumlah layar
yang sama. Publish Artifact.
```

## P2 — Pop up baca-saja untuk kedua naskah + rapikan tautan yang sudah ada

```
Di src/50-js-legal.html tambahkan window.KolavoBukaLegal('tnc'|'privasi') —
pop up baca-saja, tanpa stepper, meniru window.KolavoBukaPeraturan di
50-js-onboarding.html: judul, area bergulir .ob-gulir.ob-gulir-baca, tombol Tutup
di .ob-kaki, kunci scroll body, kembalikan fokus ke pemicu, Esc menutup.
Pakai ulang kelas CSS yang sudah ada; tambah CSS baru hanya kalau benar-benar perlu.
Di bawah judul, tampilkan baris kecil "Versi 1.0 · berlaku <tanggal>".

Lalu sambungkan pemicu yang sudah terlanjur ada tapi belum berfungsi:
- src/40-footer.html: <span>Privasi</span> jadi tombol yang memanggil
  KolavoBukaLegal('privasi'); tambahkan juga "Ketentuan" di sebelahnya.
- ekor src/50-js-pemilih-lokasi.html (~baris 140, di dalam .lgn-trust pada markup
  modal masuk): dua <a href="#0"> jadi tombol yang memanggil KolavoBukaLegal.

Jangan sentuh 30-layer-scrLengkapi.html di prompt ini.
Verifikasi: audit.py, lalu javascript_tool — panggil KolavoBukaLegal('tnc') dan
pastikan pop up muncul serta bisa digulir. Publish Artifact.
```

## P3 — Ceklist persetujuan di layar Lengkapi Profil (inti)

```
Tambahkan blok persetujuan di src/30-layer-scrLengkapi.html, tepat SEBELUM
<div class="blk-galat" id="galat">, sebagai <section> terakhir form.

Isinya, urut:
1. Ringkasan transparansi 3 baris pendek (bukan naskah panjang) —
   "Yang kami simpan", "Siapa yang bisa lihat", "Hak kamu" — tiap baris satu
   kalimat, dengan tombol teks "Selengkapnya" yang memanggil
   KolavoBukaLegal('privasi').
2. Centang WAJIB id="setujuLegal": "Saya sudah membaca dan menyetujui
   <b>Ketentuan Layanan</b> dan <b>Kebijakan Privasi</b> Kolavo, termasuk
   pemrosesan data pribadi saya sebagaimana dijelaskan di sana." Kedua nama
   naskah adalah tombol yang membuka pop up P2. Jangan dicentang secara default.
3. Centang TERPISAH dan OPSIONAL id="setujuKabar": "Boleh kirimi saya kabar
   produk dan tips mengelola komunitas lewat email." Wajib tidak tercentang.
   Pasang label "Opsional" memakai kelas .opt yang sudah ada.
   JANGAN menggabungkan dua persetujuan ini jadi satu centang — persetujuan
   harus spesifik per tujuan.

Gerbangnya di src/50-js-runtime-router.html:
- periksa() ikut memeriksa #setujuLegal; kalau belum dicentang, blok kirim,
  tandai bloknya .salah, dan gulir ke sana.
- Ubah pesan #galat supaya juga menyebut persetujuan yang belum dicentang, atau
  tampilkan pesan galat sendiri di bawah centang ("Perlu disetujui dulu sebelum
  profil dikirim.") memakai kelas .f-galat yang sudah ada.
- Pendengar reset .f.salah yang sudah ada harus ikut membersihkan tanda ini saat
  centang diisi.
- Saat kirim berhasil, simpan jejaknya di App: App.persetujuan = { legal:true,
  versi: KolavoLegal.versi, kabar:<bool>, waktu:<ISO> } — jejak persetujuan
  adalah kewajiban akuntabilitas pengendali data.

CSS baru di src/10-styles.html: pakai ulang pola .ob-setuju kalau memungkinkan,
jangan bikin komponen centang kedua dari nol.
Verifikasi: audit.py; lalu javascript_tool — isi seluruh kolom wajib, klik #kirim
tanpa mencentang, pastikan terblokir; centang, pastikan lolos. Publish Artifact.
```

---

# GELOMBANG B — pelengkap kepatuhan · BELUM DIEKSEKUSI

## P4 — Hak subjek data: menu "Data & privasi"

```
Tambahkan jalan keluar untuk hak subjek data (Pasal 5–15 UU PDP), karena
persetujuan tanpa cara menariknya tidak sah.
- src/20-nav.html: tambahkan butir "Data & privasi" di menu akun.
- src/30-layer-scrProfil.html: satu kartu berisi empat aksi —
  "Unduh data saya", "Perbaiki data", "Tarik persetujuan kabar produk",
  "Hapus akun & data" (yang terakhir bergaya merah/hati-hati dengan konfirmasi
  dan keterangan tenggat 30 hari).
- Untuk prototipe, tiap aksi cukup memanggil KolavoToast dengan kalimat hasil
  yang realistis; tidak ada backend.
Jangan menyentuh berkas milik P1–P3. Verifikasi: audit.py + peta.py. Publish.
```

## P5 — Persetujuan berbagi profil ke komunitas (tujuan terpisah)

```
Saat orang mengirim permintaan gabung ke sebuah komunitas, dia menyetujui hal
yang berbeda dari persetujuan platform: profilnya dibuka ke pengurus dan anggota
komunitas itu. Tambahkan langkah "Data yang dibagikan" di modal onboarding
(src/50-js-onboarding.html), sebelum langkah Peraturan:
- Daftar ringkas kolom yang akan terlihat pengurus vs sesama anggota.
- Tegaskan nomor WhatsApp tetap tertutup sampai kenalan dua arah.
- Satu centang: "Saya setuju profil saya dibagikan ke pengurus dan anggota
  <nama komunitas>." Pakai gerbang gulir yang sudah ada.
Konsisten dengan aturan Advance/Esensial yang berlaku di modul itu.
Verifikasi: audit.py + peta.py. Publish.
```

## P6 — Gerbang usia dari tanggal lahir

```
Form sudah meminta tanggal lahir, jadi umur di bawah 18 bisa diketahui dan
UU PDP mewajibkan persetujuan orang tua/wali untuk anak.
Di src/50-js-pemilih-tanggal.html (atau 50-js-lengkapi-profil.html kalau
anchor-nya lebih bersih): begitu tanggal lahir menunjukkan usia < 18, munculkan
catatan di bawah kolomnya — "Karena usiamu di bawah 18, persetujuan orang
tua/wali diperlukan sebelum profil dikirim" — plus satu centang konfirmasi wali.
Catatan hilang lagi kalau tanggalnya diubah ke usia 18+.
Jangan mengubah tata letak kolom lain. Verifikasi: audit.py. Publish.
```

## P7 — Pengurus sebagai pengendali bersama (layar Buat Halaman)

```
Pengurus yang membuat halaman ikut memproses data pribadi anggotanya, jadi dia
perlu menyetujui kewajibannya sendiri.
Di langkah terakhir src/30-layer-scrBuat.html (+ logikanya di
src/50-js-layar-buat.html), sebelum tombol membuat halaman, tambahkan satu
centang wajib: "Saya paham data anggota yang saya lihat hanya boleh dipakai
untuk keperluan komunitas ini, tidak boleh disebar atau dipakai untuk jualan,
dan saya tunduk pada Ketentuan Pengurus." Tautkan ke pop up TnC bagian
"Peran pengurus dan anggota".
Tombol buat halaman terkunci sampai dicentang, memakai pola .btn:disabled yang
sudah ada. Verifikasi: audit.py + peta.py. Publish.
```

---

## Urutan & ketergantungan

```
P1 (naskah)  →  P2 (pop up + tautan lama)  →  P3 (ceklist di Lengkapi Profil)
                                      ↘  P4   P5   P6   P7   (bebas urutan)
```

P2–P7 semuanya memanggil `window.KolavoLegal` / `KolavoBukaLegal`, jadi **P1 dan
P2 tidak boleh dilewati**. Berkas yang disentuh tiap prompt:

| Prompt | Berkas |
|---|---|
| P1 | `50-js-legal.html` (baru), `manifest.txt` |
| P2 | `50-js-legal.html`, `40-footer.html`, `50-js-pemilih-lokasi.html`, `10-styles.html` |
| P3 | `30-layer-scrLengkapi.html`, `50-js-runtime-router.html`, `10-styles.html` |
| P4 | `20-nav.html`, `30-layer-scrProfil.html` |
| P5 | `50-js-onboarding.html` |
| P6 | `50-js-pemilih-tanggal.html` |
| P7 | `30-layer-scrBuat.html`, `50-js-layar-buat.html` |

Hanya `10-styles.html` yang dipakai dua kali (P2 dan P3) — aman karena dieksekusi
berurutan dan anchornya beda.

Catatan teknis: `kit/split.py` punya daftar `JS` yang sudah tertinggal (10 label
vs 17 modul). Menambah `50-js-legal.html` tidak merusak `bundle.py`, tapi kalau
suatu saat perlu `split.py`, daftar itu harus diperbarui dulu.
