# DISKUSI-1: Website Structure & Hero Section
**Tanggal:** 18 Juni 2026  
**Topik:** Struktur website Cogniti.id V2 + Detail Section 1 Hero

---

## 1. Referensi Dokumen

PDF `Cogniti_Website_V2_Developer_Content_Brief.pdf` digunakan sebagai **referensi konten saja**, bukan patokan wajib. Isi konten diambil, pendekatan dan struktur didiskusikan ulang dari nol.

---

## 2. Struktur Website

### Pendekatan yang Dipilih
**Opsi A — Single long-scroll homepage + minimal sub-pages.**

Alasan: Website ini harus menciptakan **journey step-by-step** yang membuat pengunjung paham tujuan Cogniti secara bertahap. Bukan website yang bisa di-skip langsung ke bagian tertentu.

### Navigasi
```
Navbar: Logo | [anchor links] | Contact (CTA button)
```

### Sub-pages
```
/careers/[role]  — detail per lowongan
```

### Urutan Section Homepage (Final)
```
1. Hero           — hook pertama, kesan pertama
2. Manifesto      — "dunia punya masalah, ini cara kami melihatnya"
3. The Problem    — masalah nyata yang Cogniti address
4. The Shift      — pendekatan/solusi Cogniti
5. Capabilities   — ini yang kami bangun
6. Deployments    — ini buktinya sudah jalan
7. Philosophy     — ini kenapa kami percaya melakukannya
8. Careers        — bergabung dengan misi ini
9. Contact        — mulai percakapan
```

### Alasan Urutan
Urutan dipilih berdasarkan logika psikologi pengunjung:
> "Ini yang kami bangun → ini buktinya sudah jalan → ini kenapa kami percaya melakukannya"

Lebih convincing dibanding memulai dari philosophy karena visitor **melihat bukti dulu** sebelum menerima worldview.

### Keputusan Tambahan
- **Tidak ada intro/pause page** sebelum Manifesto. Hero sudah cukup berfungsi sebagai pintu masuk.
- **Philosophy** cukup jadi section di homepage, tidak perlu halaman terpisah.
- **Deployments** cukup jadi section di homepage, tidak perlu halaman terpisah.

---

## 3. Section 1 — Hero (Detail Final)

### Tujuan
Membuat pengunjung pertama kali merasa bahwa Cogniti bukan vendor biasa. Hero harus **impressive, unik, dan immersive** — menciptakan rasa ingin tahu yang mendorong meeting request, partnership inquiry, investor conversation, dan aplikasi kandidat berkualitas.

### Copywriting
```
Label kecil:    COGNITI.ID

Headline:       Building Systems That Think.

Subheadline:    We design intelligence layers that connect
                people, infrastructure, and decisions —
                for organizations that need to act faster
                than the complexity they face.

CTA Primary:    [Request a Meeting]
CTA Secondary:  [Explore Our Work ↓]
```

**Alasan dua CTA:**
- Visitor yang sudah siap → langsung Request a Meeting
- Visitor yang masih exploring → Explore Our Work, tapi tetap ada anchor ke bawah

### Visual & Layer System
```
Layer 1 (bottom): Video sequence asset1 (frame_0001 → frame_0245)
                  Opacity ~15-20%
                  Berfungsi sebagai depth/atmosphere, bukan focal point

Layer 2 (middle): Particle network reaktif cursor
                  + Glowing nodes (beberapa titik menyala lebih terang)
                  + Data flow lines (garis tipis mengalir antar node)

Layer 3 (top):    Konten teks (label, headline, subheadline, CTA)
```

### Tentang Asset (asset/asset1)
- **Source:** AI-generated video dari KlingAI 3.0 Omni — 245 frames
- **Sequence cerita visual:**
  - Frame 1-50: Figur manusia profesional, purple/pink neon environment
  - Frame 50-160: Data flow lines mulai mengelilingi figur
  - Frame 160-200: Figur berubah menjadi neural network face + data visualization
  - Frame 200-245: Fade ke gelap total
- **Alasan pakai Opsi 3 (background layer):** Konsep video relevan tapi warna terlalu ramai (pink magenta + green matrix = terasa gaming). Dijadikan subtle depth layer dengan opacity rendah agar tetap premium.
- **Catatan:** KlingAI watermark harus di-crop/remove sebelum production.

### Scroll Behavior (Transisi Hero → Manifesto)
```
Visitor scroll ke bawah
→ Video layer fade out
→ Particle network mulai dissolve/pecah
→ Particles reform menjadi node network
→ Masuk Section 2 Manifesto
   (background sudah berupa jaringan tipis)
```

Transisi ini membuat Hero dan Manifesto terasa **satu dunia yang sama**, bukan dua section terpisah. Secara visual sudah bercerita tentang intelligence infrastructure tanpa satu kata pun.

### Implementasi Notes
```
Background video:   Canvas / video tag, opacity CSS
Particle system:    Three.js / Canvas API, reaktif ke mousemove
Glowing nodes:      Shader glow atau CSS radial gradient
Data flow lines:    Animasi path dengan GSAP atau Three.js
Scroll dissolve:    GSAP ScrollTrigger tied to scroll progress
```

---

## 4. Keputusan yang Belum Dibahas

Section 2-9 belum didiskusikan. Akan dilanjutkan di diskusi berikutnya.

```
[ ] Section 2 - Manifesto
[ ] Section 3 - The Problem
[ ] Section 4 - The Shift
[ ] Section 5 - Capabilities
[ ] Section 6 - Deployments
[ ] Section 7 - Philosophy
[ ] Section 8 - Careers
[ ] Section 9 - Contact
```

---

## 5. Status

| Item | Status |
|------|--------|
| Struktur website & sitemap | Selesai |
| Navigasi | Selesai |
| Urutan section | Selesai |
| Section 1 Hero — copy | Selesai |
| Section 1 Hero — visual/layer | Selesai |
| Section 1 Hero — scroll behavior | Selesai |
| Section 2-9 | Belum dibahas |
| Build / Development | Belum dimulai |
