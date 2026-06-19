# Analisis UI/UX — Website JUNNI (junni.co.jp)

> Berdasarkan screen recording 72 detik, diekstrak 2169 frame pada 30fps.

---

## Color System

Hanya 3 warna utama yang digunakan di seluruh halaman:

| Warna | Kode | Digunakan di |
|---|---|---|
| Jet Black | `#0D0D0D` | Hero, Works, Recruit |
| Neon Lime | `~#BDFF00` | About, Footer |
| Off-White | `~#F0F0F0` | Service |

Pergantian warna antar section bukan sekadar estetika — ia berfungsi sebagai **sinyal navigasi visual** yang memberi tahu user bahwa konten telah berganti tanpa perlu membaca label.

---

## Section-by-Section Breakdown

### ① HERO

- Background hitam dengan **grid pattern** samar sebagai tekstur
- Logo `JUNNI` putih berukuran masif di tengah layar
- Tagline Jepang di bawah logo: *"自由に、ユニークに世界に届ける"*
- **"SCROLL DOWN"** ditampilkan sebagai circular rotating text — cue navigasi yang subtle, tidak mengganggu
- Navbar tidak terlihat, hanya `MENU ···` di pojok kanan atas
- Cursor default browser

**Elemen UX penting:**
- Tidak ada call-to-action eksplisit — user didorong explore via scroll
- Kepadatan konten sangat rendah, memberi ruang napas maksimal

---

### → Transisi HERO → ABOUT

> **Teknik: Hard Cut Warna**

Background langsung **flood menjadi neon lime** — bukan fade, bukan slide, tapi seketika. Perubahan warna yang agresif ini efektif sebagai "scene change" yang menegaskan bahwa halaman memasuki zona baru.

---

### ② ABOUT

- Full **neon lime** background
- Headline `ASOBIGOKORO × TECHNOLOGY` dalam **outlined/stroke font** berskala sangat besar di bagian atas
- Body text Jepang di-reveal **line-by-line via scroll trigger** — teks baris berikutnya terlihat ghost/samar sebelum muncul penuh
- Maskot **tapir kecil dengan hati** muncul di antara teks sebagai brand character
- CTA: tombol dark rounded pill `ABOUT JUNNI ›`

**Elemen UX penting:**
- Text reveal line-by-line memaksa user untuk membaca perlahan — menciptakan ritme storytelling
- Maskot muncul pertama kali di sini, membangun identitas brand yang playful
- CTA button dark di atas background lime = kontras tinggi, tidak perlu warna aksen tambahan

---

### → Transisi ABOUT → WORKS

> **Teknik: Venetian Blind Wipe — Versi 1**

Ini transisi paling dramatis di seluruh halaman. **Horizontal stripes hitam membelah layar** dari atas ke bawah secara bersamaan, seperti tirai teater yang menutup. Di celah-celah stripes tersebut, teks `WORKS` dalam outlined font muncul berulang-ulang — sehingga label section sekaligus menjadi elemen animasi transisi itu sendiri.

---

### ③ WORKS

- Background hitam kembali
- `WORKS` dalam **outlined font full-screen** + efek **ripple/wave** di setiap huruf (garis bergelombang di atas dan bawah setiap karakter)
- Project cards ditampilkan satu per satu saat scroll dengan efek **3D perspective tilt** — kartu pertama muncul melengkung seperti silinder sebelum "membuka" menjadi flat
- Setiap card memiliki:
  - Visual project besar yang dominan
  - Nama project dalam bold berskala masif
  - Subtitle Jepang kecil di bawahnya
- **Custom cursor**: teks `MORE DETAIL ·` berputar melingkar mengikuti posisi cursor saat hover di atas card — menggantikan tooltip standar browser
- Urutan project yang ditampilkan:
  1. BaSICA — *株式会社BaSICA コーポレートサイトリニューアル*
  2. Alche, Inc — *Alche株式会社 コーポレート*
  3. ONE PIECE BASE — *アプリ開発/制作*
  4. M@STER EXPO
  5. `and more...` — *制作実績一覧ページ*

**Elemen UX penting:**
- Custom rotating cursor = pengganti hover tooltip yang jauh lebih immersive
- Efek 3D cylinder saat card muncul memberi kesan depth tanpa JavaScript berat
- "and more..." sebagai penutup works memberikan rasa kelengkapan sekaligus mendorong user ke halaman Works

---

### → Transisi WORKS → SERVICE

> **Teknik: Venetian Blind Wipe — Versi 2**

Sama persis dengan transisi About→Works, namun kali ini stripes berwarna **off-white/light** membelah section gelap, dan label yang muncul adalah `SERVICE`. Konsistensi teknik ini membangun **bahasa visual yang terprediksi** — user mulai mengenali pola transisi.

---

### ④ SERVICE

- Background **off-white/light grey** — kontras ekstrem dari 2 section sebelumnya yang gelap. Ini section paling "tenang" secara visual
- `SERVICE` dalam **outlined lime green** full-screen di awal section (konsisten dengan treatment WORKS)
- Daftar layanan bernomor 01–06:
  1. Virtual Gallery — *Webブラウザで閲覧可能なバーチャルギャラリーの企画・デザイン・開発*
  2. NFT (Non Fangible Token) — *NFTの発行、プロジェクト運営*
  3. AR Experience — *ブラウザベースでのWeb AR / XRの企画・デザイン・開発*
  4. GPS Check in — *GPSを活用したスマートフォン連動のチェックイン機能*
  5. Access Control System — *イベント等の入場管理システム機能*
  6. Live Streaming — *LIVEイベントの動画配信プラットフォーム*
- **Hover state**: row yang aktif **flip visual** — background menjadi hitam, teks terang, nomor berubah menjadi neon lime
- Nomor di kiri menggunakan font ghost/outline berskala besar sebagai dekorasi
- CTA: `OUR SERVICE ›` sebagai text link (bukan button pill)

**Elemen UX penting:**
- List format membuat 6 layanan mudah di-scan secara vertikal
- Hover invert row memberi feedback langsung tanpa loading
- Background terang sengaja dipakai untuk "istirahat" visual di tengah halaman yang dominan gelap

---

### → Transisi SERVICE → RECRUIT

> **Teknik: Award Logos Divider**

Bukan venetian blind kali ini. Background kembali ke hitam, lalu **grid logo award** muncul sebagai pembatas:
- awwwards. · FWA · CSSDA · The Webby Awards
- CSS WINNER · CSSREEL · Design Awards Asia

Blok ini berfungsi sebagai **social proof** sekaligus visual breather sebelum masuk ke section Recruit. Efektif karena award logos tidak membutuhkan penjelasan teks.

---

### ⑤ RECRUIT

- `RECRUIT` dalam **typography ultra-besar** yang memenuhi seluruh layar — lebih besar dari WORKS dan SERVICE
- Kemudian berganti ke preview halaman `JUNNI IS...`:
  - Foto kantor (thumbnail kecil di pojok)
  - Key visual abstract 3D full-frame sebagai gambar utama
  - Teks filosofi perusahaan sebagai overlay
  - **Carousel dots** di bawah gambar (6 dots)
- Dua CTA sejajar: `JUNNI IS... ↗` (eksternal link) dan `RECRUIT ›` (internal)

**Elemen UX penting:**
- Typography masif sebagai opener section = deklarasi yang percaya diri
- Preview "JUNNI IS..." memberi nuansa culture sebelum user memutuskan apply
- Dua CTA berbeda tujuan: yang satu brand storytelling, yang satu action

---

### → Transisi RECRUIT → FOOTER

> **Teknik: Wave Sweep**

Kurva **neon lime naik dari bawah layar** seperti gelombang yang menyapu — menutup section gelap dan membuka footer. Ini satu-satunya transisi yang menggunakan kurva organik, berbeda dari semua transisi sebelumnya yang berbasis garis horizontal.

---

### ⑥ FOOTER

- Background **neon lime** — menutup loop visual dengan section About, menciptakan konsistensi pembuka-penutup
- Logo `JUNNI` hitam berskala besar di tengah
- Tagline: *"自由に、ユニークに。"* (Freely, Uniquely.)
- **Navigation terbuka** dalam 2 kolom grid:
  - Kolom kiri: TOP, WORKS, RECRUIT
  - Kolom kanan: ABOUT, SERVICE, CONTACT
- Social links: X · Facebook · Instagram · note
- `PAGE TOP` button di kanan bawah (double chevron ↑)
- **Floating widget** `Hello ♡` dengan maskot tapir — chat/contact prompt yang muncul di pojok kanan bawah

**Elemen UX penting:**
- Footer warna lime = konsistensi, bukan sekadar hitam standar
- Navigation terbuka di footer = backup untuk user yang sudah sampai bawah
- Floating "Hello ♡" widget menutup pengalaman dengan tone yang hangat dan playful

---

## Pola Desain Global

### Teknik Transisi yang Digunakan

| Transisi | Teknik |
|---|---|
| Hero → About | Hard cut warna (hitam → lime) |
| About → Works | Venetian blind horizontal wipe + label section |
| Works → Service | Venetian blind horizontal wipe + label section |
| Service → Recruit | Award logos divider block |
| Recruit → Footer | Wave sweep organik (lime dari bawah) |

### Elemen UI yang Konsisten

| Elemen | Implementasi |
|---|---|
| Section title | Outlined/stroke font full-screen sebagai opener |
| CTA utama | Dark pill button dengan teks lime/putih |
| CTA sekunder | Text link dengan `›` arrow |
| Scroll cue | Circular rotating text ("SCROLL DOWN", "MORE DETAIL") |
| Brand character | Tapir kecil muncul di About, Footer, floating widget |
| Navigation | Hidden hamburger `MENU ···`, buka sebagai overlay 2 kolom |

### Ritme Visual

```
HITAM (Hero)
  ↓ hard cut
LIME (About)
  ↓ venetian blind
HITAM (Works)
  ↓ venetian blind
PUTIH (Service)
  ↓ award divider
HITAM (Recruit)
  ↓ wave sweep
LIME (Footer)
```

Pola hitam–lime–hitam–putih–hitam–lime ini membentuk **ritme warna yang terprediksi** tanpa terasa monoton, karena setiap section gelap memiliki konten yang berbeda secara visual.

---

## Kesimpulan

Website JUNNI menggunakan pendekatan **scroll-driven storytelling** yang sangat konsisten. Kekuatan utamanya:

1. **Sistem warna minimal** — 3 warna saja, tapi dipakai dengan sangat intentional
2. **Transisi sebagai konten** — venetian blind bukan sekadar animasi, tapi sekaligus label section
3. **Typography sebagai hero visual** — teks besar menggantikan ilustrasi berat
4. **Custom interaction** — rotating cursor, line-by-line reveal, 3D card tilt memberikan kesan premium tanpa UI yang ramai
5. **Brand character yang konsisten** — maskot tapir muncul di titik-titik strategis untuk menjaga tone playful

---

*Analisis berdasarkan screen recording junni.co.jp — 2169 frame, 30fps, 72 detik*
