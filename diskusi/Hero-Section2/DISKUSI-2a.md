# DISKUSI-2a — Logo CSI sebagai Elemen Transisi & Ambient

## Topik

Eksplorasi penggunaan logo CSI (`asset/csi_test_logo_lagi-removebg-preview.png`) sebagai elemen visual di antara section. Dimulai dari ide logo sebagai transisi antar-section, berevolusi menjadi ambient watermark dengan animasi.

---

## 1. Ide Awal — Logo sebagai Transisi Antar-Section

**Pertanyaan:** Apakah logo bisa dipakai sebagai transisi di setiap perpindahan section?

**Keputusan: Tidak dipakai di setiap section.**

Alasan:
- Muncul berulang di 5–6 section akan terasa repetitif dan basi
- Logo detail & circular — efeknya lemah kalau muncul terlalu sering

**Opsi yang dievaluasi:**

| Opsi | Deskripsi | Keputusan |
|------|-----------|-----------|
| A | Logo hanya sekali sebagai gateway intro/loading | Tidak dipilih saat ini |
| **B** | **Logo muncul di transisi hero→manifesto saja, 1x momen dramatik** | **Dipilih** |
| C | Logo sebagai watermark kecil di tiap section header | Tidak dipilih |

---

## 2. Iterasi Implementasi

### Iterasi 1 — Logo sebagai Transition Overlay (scroll-driven)

Logo muncul saat `#hero-overlay` menggelap, lalu fade out di awal manifesto.

```js
// hero onUpdate
const logoP = Math.max(0, Math.min(1, (p - LOGO_IN_START) / (LOGO_IN_END - LOGO_IN_START)));
logoEl.style.opacity = logoP;
logoImg.style.transform = `scale(${0.82 + logoP * 0.18})`;

// manifesto onUpdate
const logoOutP = Math.max(0, 1 - p / LOGO_OUT_END);
logoEl.style.opacity = logoOutP;
```

**Masalah:** Logo terlalu kecil, timing terlalu lama (muncul terlalu lambat), dan efek scale terasa kasar.

---

### Iterasi 2 — Logo sebagai Ambient Watermark (always-on)

Konsep berubah: logo tidak perlu jadi transition element, tapi **selalu ada sebagai watermark yang berdenyut** (sangat transparan).

- Hapus semua JS scroll logic untuk logo
- Gunakan CSS animation untuk opacity pulse

```css
#logo-transition {
  animation: logo-breathe 5s ease-in-out infinite;
}
@keyframes logo-breathe {
  0%, 100% { opacity: 0.04; }
  50%       { opacity: 0.11; }
}
```

**Masalah:** Berdenyut opacity saja kurang menarik. User ingin efek yang lebih dinamis — seperti berputar 3D.

---

### Iterasi 3 — Animasi Gerak: Z-Rotation vs rotateY Pendulum

Karena tidak ada aset 3D, solusi: simulasi 3D dengan CSS.

**Dua opsi diimplementasikan secara paralel:**

**Opsi A — Slow Z-rotation (`coba4`)**
- Logo berputar 360° penuh, 45 detik/putaran
- Seperti seal/compass yang hidup dan mekanik
- Teks "COGNITIVE SOLUTION INDONESIA" di ring tetap readable
- Kombinasi dengan `logo-glow` (filter + brightness) untuk efek bernafas

```css
@keyframes logo-spin {
  to { transform: rotate(360deg); }
}
@keyframes logo-glow {
  0%, 100% { filter: drop-shadow(0 0 30px rgba(255,255,255,0.08)) brightness(0.8); }
  50%       { filter: drop-shadow(0 0 80px rgba(255,255,255,0.3)) brightness(1.25); }
}
```

**Opsi B — rotateY Pendulum 3D (`coba5`)**
- Logo berayun dari -82° ke +82° dan balik, 10 detik/siklus
- Efek koin/medali yang melayang di 3D space
- `backface-visibility: hidden` untuk mencegah teks terbalik/mirror
- `perspective: 700px` di parent untuk kedalaman

```css
@keyframes logo-3d {
  0%, 100% { transform: perspective(700px) rotateY(-82deg); }
  50%       { transform: perspective(700px) rotateY(82deg); }
}
```

---

### Iterasi 4 — Logo Muncul Hanya Saat Transisi (hybrid)

User meminta: logo **tidak ada di awal**, baru muncul saat transisi hero→manifesto, lalu tetap ada sebagai ambient selama manifesto.

**Lifecycle logo (final):**

| Scroll position | Opacity logo |
|---|---|
| Hero awal (p = 0 → 0.96) | 0 — tidak terlihat |
| Hero fadeout (p = 0.96 → 1.0) | 0 → 0.10 — muncul bersamaan layar menggelap |
| Seluruh manifesto | 0.10 — ambient watermark tetap ada |
| Keluar manifesto → section 3 | Fade out 1.2 detik |
| Kembali ke manifesto | Fade in 0.8 detik |

**Implementasi:**

```js
// Config
const LOGO_IN_START = 0.96;
const LOGO_IN_END   = 1.00;
const LOGO_AMBIENT  = 0.10;

// Hero onUpdate — logo fade in
logoEl.style.opacity = Math.max(0, Math.min(1,
  (p - LOGO_IN_START) / (LOGO_IN_END - LOGO_IN_START)
)) * LOGO_AMBIENT;

// Manifesto callbacks
onLeave: () => {
  gsap.to(logoEl, { opacity: 0, duration: 1.2, ease: 'power1.in' });
},
onEnterBack: () => {
  gsap.killTweensOf(logoEl);
  gsap.to(logoEl, { opacity: LOGO_AMBIENT, duration: 0.8, ease: 'power1.out' });
},
onLeaveBack: () => {
  gsap.killTweensOf(logoEl);
  // ... reset manifesto state
},
```

**Catatan penting:** `gsap.killTweensOf(logoEl)` dipakai di `onLeaveBack` dan `onEnterBack` untuk mencegah tween bentrok saat user scroll bolak-balik.

---

## 3. Perbaikan FADEOUT_START (bugfix)

Ditemukan di iterasi ini: nilai `FADEOUT_START = 1.00` dan `FADEOUT_END = 1.01` dari coba3 tidak berfungsi di coba4 karena `self.progress` maxes at `1.0` — overlay tidak pernah muncul.

**Fix:**
```js
const FADEOUT_START = 0.96;  // was 1.00
const FADEOUT_END   = 1.00;  // was 1.01
```

---

## 4. File yang Dimodifikasi

| File | Perubahan |
|------|-----------|
| `html/coba4/index.html` | Opsi A: logo + slow Z-rotation 45s |
| `html/coba5/index.html` | Opsi B: logo + rotateY pendulum 3D 10s (copy dari coba4) |

---

## 5. Status

Dua implementasi (`coba4` dan `coba5`) dalam tahap perbandingan. Keputusan final (A vs B) belum ditentukan.
