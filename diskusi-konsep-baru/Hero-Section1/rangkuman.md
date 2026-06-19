# Rangkuman Diskusi — Hero & Section 1 Landing Page Cogniti.id

> Sesi diskusi: Juni 2025  
> File prototype: `html/coba6/index.html`  
> Referensi brief: `Cogniti_Website_V2_Developer_Content_Brief.pdf`  
> Referensi konsep: `diskusi-konsep-baru/konsep.md` (analisis junni.co.jp)

---

## 1. Brief Cogniti — Ringkasan Landing Page

### Positioning Utama
**Intelligence Infrastructure Company** — bukan software house, bukan SaaS catalog.  
Kesan utama yang harus diciptakan: *misterius, sophisticated, futuristic, serius.*

### Struktur 9 Section Homepage

| # | Section | Headline | Tujuan |
|---|---|---|---|
| 1 | Hero | "Building Systems That Think." | Kesan pertama, cinematic, minimal |
| 2 | Manifesto | 10 statements scroll | Bangun worldview, jangan langsung bicara produk |
| 3 | The Challenge | 3 panel: Gov / Enterprise / Communities | Tunjukkan masalah market |
| 4 | The Shift | "From Information To Action." | Transisi dari software ke intelligence layer |
| 5 | Living Architecture | "A Living Architecture For Decisions." | Centerpiece — 7 node network tanpa sebut nama produk |
| 6 | Selected Deployments | 5 kategori, no logo, no screenshot | Kredibilitas tanpa buka detail |
| 7 | Philosophy | 7 statements pinned | Positioning yang memorable |
| 8 | Careers | "Build What Comes Next." | Ajakan misi, bukan job posting |
| 9 | Contact | "Let's Start A Conversation." | Form pendek, 6 inquiry type |

### Color System (dari brief)

| Token | Hex | Penggunaan |
|---|---|---|
| Primary Background | `#050816` | Background utama, 85% dominasi |
| Primary Text | `#FFFFFF` | Headline & body |
| Primary Accent | `#00D8FF` | CTA, glow, link aktif |
| Rare Accent | `#8F5CFF` | Maks 5% |
| Muted Text | `#AAB4C0` | Secondary, caption |

### Larangan Keras (Non-Negotiable)
- Jangan sebut nama produk: JENNA, Desa+, Medusa, HIConnect
- Jangan tampilkan screenshot dashboard
- Jangan buat pricing section
- Jangan pakai template SaaS umum
- Jangan terlalu banyak neon/gradient
- Jangan pakai stock photo corporate generik

---

## 2. Referensi Konsep — JUNNI (junni.co.jp)

Analisis berbasis screen recording 72 detik, 2169 frame @ 30fps.

### Elemen UX JUNNI yang Relevan untuk Cogniti

| Pattern | Deskripsi |
|---|---|
| Scroll-driven storytelling | Satu pesan per viewport, user dipaksa membaca perlahan |
| Section title full-screen | Outlined font besar sebagai opener setiap section |
| Venetian blind transition | Horizontal stripes membelah layar, label section muncul di celah |
| Line-by-line text reveal | Teks muncul per baris saat scroll, baris berikutnya ghost sebelum aktif |
| List hover flip | Row hover: background invert, nomor berubah warna |
| Custom rotating cursor | Teks berputar melingkar menggantikan tooltip browser |
| Hidden navigation | `MENU ···` di pojok kanan atas, buka sebagai overlay |

### Yang Tidak Diadopsi dari JUNNI
- Hard cut color flood (hitam → lime → putih) — terlalu abrupt untuk dark immersion Cogniti
- Pergantian warna background per section — bertentangan dengan `#050816` dominan 85%
- Mascot brand character — Cogniti terlalu serius untuk ini
- Venetian blind versi warna kontras — diganti versi dark adapted

---

## 3. Keputusan Konsep Final: Hybrid Approach

> **Pinjam *cara bercerita* JUNNI, bukan *estetika*-nya.**

### Mapping Pattern JUNNI → Cogniti Dark System

| Elemen | JUNNI Original | Cogniti Adaptasi |
|---|---|---|
| Section opener | Outlined font di atas background berwarna | Outlined font stroke `#00D8FF` di atas `#050816` |
| Venetian blind | Stripes warna kontras (lime/putih) | Dark stripes `#050816` + cyan glow tipis di tepi |
| Text reveal | Line-by-line opacity | Line-by-line + cyan underline `#00D8FF` pada active state |
| List hover | Row flip ke hitam + lime | Row shift ke `#0D1B2E` + left border cyan |
| Rotating cursor | Teks berputar generic | `EXPLORE ·` untuk nodes, `CONNECT · MEET US ·` untuk CTA |
| Ritme visual | Warna bergantian per section | Particle density bergantian per section |

### Ritme Density (menggantikan ritme warna JUNNI)

```
Hero            → particles sparse, banyak void
Manifesto       → particles mulai muncul di edge
The Challenge   → panels dengan border cyan tipis
The Shift       → typography masif, particles pause
Living Arch     → particles paling dense, node network aktif
Deployments     → particles meredup, cards muncul
Philosophy      → kembali sparse, satu light point
Contact         → minimal, satu form di tengah darkness
```

---

## 4. Prototype — `html/coba6/index.html`

### Stack
- GSAP + ScrollTrigger (CDN)
- Canvas API (particles hero + node network)
- Google Fonts: Syne (headlines), Inter (body)
- Vanilla JS, zero dependencies tambahan

### Fitur yang Diimplementasi

**Animasi & Interaksi:**
- Canvas particle system di Hero — 120 partikel, react ke mouse (push away), koneksi antar partikel dengan garis tipis
- GSAP ScrollTrigger pinned scroll untuk Manifesto (10 statements) dan Philosophy (7 statements)
- Venetian blind dividers antara setiap section — 8 stripes dark dengan cyan glow edge, label section outlined muncul di tengah, trigger on scroll
- Canvas node network di Living Architecture — 7 nodes, data-flow dots berjalan di sepanjang edge, hover glow per node
- Manifesto counter (01/10) di pojok kanan bawah saat pinned
- The Shift: words light up secara berurutan saat scroll masuk viewport

**UI Components:**
- Custom cursor: dot `#00D8FF` + ring semi-transparent
- Rotating cursor text (SVG `textPath`) — `EXPLORE ·` untuk hover node/card, `CONNECT · MEET US ·` untuk hover CTA button
- Navbar: transparent default, `rgba(5,8,22,0.85)` + backdrop blur saat scroll > 60px
- Menu overlay fullscreen: link dengan outlined font hover effect
- Careers list: JUNNI-style hover — left border cyan 2px muncul, row shift ke dark-blue, padding kiri animate
- Contact form: border-bottom only input style, submit fake success message
- Footer minimal: brand + nav links + copyright

---

## 5. Evolusi Design CTA Button "Request a Meeting"

Iterasi bertahap dari diskusi:

### Iterasi 1 — Vertical Slide (Teks Saja)
- Dua layer teks (`.btn-text` + `.btn-text-hover`) dalam `.btn-inner` `overflow: hidden`
- Hover: keduanya `translateY(-100%)` — teks lama keluar atas, teks baru masuk dari bawah
- **Problem:** tidak terlihat karena warna background dan teks sama persis

### Iterasi 2 — Vertical Slide + Invert Warna
- Background awal: cyan `#00D8FF`, teks gelap
- Hover: background flip ke `#050816`, teks bawah warna cyan
- **Problem:** user merasa transisi kurang natural (warna invert lebih logis dibalik)

### Iterasi 3 — Balik Arah Invert
- Default: background gelap, teks cyan → hover: background cyan, teks gelap
- **Problem:** teks dan border default terlalu terang / tidak ada kesan "dormant"

### Iterasi 4 — Grey Muted Default
- Default: border `rgba(170,180,192,.25)`, teks `rgba(170,180,192,.5)` — kesan mati
- Hover: background flood cyan, teks gelap slide masuk — kesan hidup
- **Feedback:** sudah benar tapi efek slide masih belum cukup terlihat

### Iterasi 5 (Final) — 3D Cube / rotateX Flip ✓

**Konsep:** 2 face dalam satu elemen dengan `transform-style: preserve-3d`

```
Default:          Hover (mid-flip):     Hover (selesai):
┌──────────┐      ╱──────────╱          ┌──────────┐
│ muted    │    ╱  ▓▓▓▓▓▓▓▓ ╱          │▓ REQUEST ▓│
│ grey     │   ──────────               │▓ MEETING ▓│
└──────────┘   (rotasi 3D)              └──────────┘
```

**Implementasi:**
```css
.btn-primary            { perspective: 500px; }
.btn-inner              { transform-style: preserve-3d;
                          transform-origin: center top;   /* poros = atas */
                          transition: transform .55s cubic-bezier(0.23, 1, 0.32, 1); }
.btn-text               { /* front face — grey muted */ }
.btn-text-hover         { transform: rotateX(90deg);      /* face nunggu di bawah */
                          transform-origin: center top;
                          background: var(--accent);
                          color: var(--bg); }
.btn-primary:hover
  .btn-inner            { transform: rotateX(-90deg); }   /* face bawah naik ke atas */
```

**Arah flip:** bottom → top (dari bawah ke atas)
- Poros putaran di `center top` — bagian atas sebagai engsel
- Face baru "naik" dari bawah ke depan
- Terasa seperti sesuatu yang emerge/aktif, bukan jatuh
- Sesuai dengan brand tone Cogniti: intelligence yang "muncul ke permukaan"

**State:**
- Default: border `rgba(170,180,192,.2)`, teks `rgba(170,180,192,.45)` — dormant
- Hover: face baru cyan solid `#00D8FF`, teks gelap `#050816` — fully alive

---

## 6. Catatan Penting untuk Development Lanjutan

- **Rotating cursor** perlu dua mode text — sudah diimplementasi via JS `cursorTextPath.textContent`
- **`#8F5CFF` (rare accent)** belum digunakan di prototype ini — reserved untuk accent sangat terbatas (maks 5%)
- **Mobile:** node network canvas perlu simplified fallback untuk touch devices
- **GSAP ScrollTrigger pinning** Manifesto + Philosophy menambah total scroll distance signifikan — perlu dikalibrasi untuk UX mobile
- **Living Architecture** node positions menggunakan relative `rx`/`ry` — responsive by design
- **CMS fields** yang perlu disiapkan untuk manifesto & philosophy: array of strings, editable tanpa redeploy
