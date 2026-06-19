# DISKUSI-1a: Hero — Scroll-Driven Video & Refinement
**Tanggal:** 19 Juni 2026
**Topik:** Iterasi Section 1 Hero setelah prototype coba1

---

## 1. Status Prototype

File `html/coba1/index.html` sudah dibuat berdasarkan DISKUSI-1.md.

**Feedback:** Sudah bagus tapi kurang impressive. Hero butuh intro yang lebih kuat sebelum teks muncul.

---

## 2. Ide Baru — Scroll-Driven Video

### Konsep
Asset `asset/asset1` (245 frame JPG) dimainkan **frame by frame berdasarkan scroll position**, bukan auto-play berbasis waktu.

- Hero section di-**pin** (halaman tidak bergerak)
- User scroll → frame maju pelan-pelan
- Setelah video selesai → teks muncul → hero unpin → scroll lanjut normal

### Kenapa Ini Tepat
Narrative arc video kebetulan sempurna sebagai visual story:
```
Frame 1–50    : Figur manusia profesional → siapa yang kita bantu
Frame 50–160  : Data flow mulai mengelilingi figur → ini yang terjadi
Frame 160–200 : Figur berubah menjadi neural network face → transformasinya
Frame 200–245 : Fade ke gelap total → canvas untuk teks muncul
```
Tanpa satu kata pun, user sudah punya konteks sebelum membaca headline.

Konsisten dengan prinsip DISKUSI-1: *"bukan website yang bisa di-skip langsung ke bagian tertentu."* Scroll distance yang panjang adalah **fitur**, bukan bug.

---

## 3. Keputusan — Timing Teks

### Opsi yang Didiskusikan

| | Timing | Pro | Con |
|---|---|---|---|
| **Opsi A** | Teks muncul setelah video gelap total (~frame 230+) | Dramatic reveal, narrative arc video termanfaatkan penuh | User scroll lebih jauh sebelum lihat konten |
| **Opsi B** | Teks fade in saat video sudah gelap sebagian (~frame 180+) | Lebih cepat sampai ke isi | Less dramatic, memotong cerita visual di tengah |

### Keputusan: **Opsi A**

Teks muncul setelah video hampir gelap total. Frame 200–245 adalah fade to black yang natural — dari kegelapan itulah headline muncul. Momen reveal yang kuat, bukan sekadar halaman yang load.

---

## 4. Pertimbangan Teknis

### Asset Size
- 245 frame × ~150–200KB per JPG = **estimasi 35–50MB**
- Semua frame harus dipreload sebelum experience bisa berjalan mulus

### Justifikasi
Target audience Cogniti adalah enterprise, investor, kandidat senior — bukan user random dengan koneksi lemah. Asset size ini **justifiable**.

### Loading State
Diperlukan loading state yang on-brand, bukan spinner generik. Opsi yang dipertimbangkan:
- Progress bar tipis di atas layar
- Persentase kecil di tengah layar dengan background hitam

---

## 5. Flow Final yang Disepakati

```
1. Loading state (preload semua 245 frame)
2. Hero section di-pin
3. User scroll → frame 1–245 maju (scroll-driven)
4. Frame ~230: teks mulai fade in dari gelap
5. Frame 245: teks fully visible, particle network muncul
6. Hero unpin → scroll normal lanjut ke Section 2 Manifesto
```

---

## 6. Status

| Item | Status |
|------|--------|
| Prototype coba1 (auto-play video + particles) | Selesai |
| Keputusan scroll-driven video | Selesai |
| Keputusan timing teks (Opsi A) | Selesai |
| Implementasi coba2 (scroll-driven) | Belum dimulai |
