# Pura Senja Bali (Candi Bentar Kertas) — Referensi Template Animasi 2.5D

Template referensi undangan digital berbasis **2.5D Multiplane Papercut Parallax** dengan tema budaya dan alam Bali (**Senja Ubud** & **Purnama Nusa**). Dapat langsung dijalankan lewat `file://` (klik dua kali `index.html`) tanpa build step.

## Struktur Berkas

| Berkas | Fungsi |
|---|---|
| `index.html` | Sampul (`#dl-cover`), panggung `390×844` (`#dl-content`), pengalih tema, tombol musik, HUD kontrol timeline, dan container modal. |
| `css/stage.css` | Token palet `ubud` (*Senja Ubud*) & `nusa` (*Purnama Nusa*), `scroll-behavior: auto`, tata letak `dl-stage` / `dl-box` / `dl-frame`, HUD, dan modal. |
| `css/animations.css` | Animasi mikro GPU: sprite 2-frame `step-end` (`.bl-fr` pembawa Gebogan & pasangan Sembah), langkah (`.bl-langkah`), ayunan Penjor (`.bl-ayun-atas`), napas (`.bl-napas`), kepak burung (`.bl-kepak`), dan kabut gradasi (`.bl-kabut`). |
| `js/assets.js` | Aset SVG berlapis Bali (*Mount Agung*, *Subak Terraces*, *Split Candi Bentar*, *Penjor*, *Bale Bengong*, *Gebogan 2-frame*, *Kori Agung*, *Tanah Lot*, *Pintu Kori*, *Padma Mandala*, *Kamboja*). |
| `js/scene-data.js` | Konfigurasi `1060vh`, `bakeCurve()`, 5 babak (`0%–100%`), dan 9 layer transisi global daur ulang (`z=60..63`). |
| `js/timeline-engine.js` | Mesin interpolasi `sampleTl()`, *layer culling*, penskalaan `stageScale()`, *virtual auto-scroll*, dan sinkronisasi scroll manual. |
| `js/app.js` | Parameter tamu `?to=Nama+Tamu`, Web Audio API nada *Pelog Selisir* Bali, pengalih tema, HUD, dan 5 modal interaktif penutup. |

## Ciri Khas Mekanik Template Ini

1. **Candi Bentar Membelah (Split Gate)**: Pada Babak 1, sisi kiri dan kanan gerbang dipisah ke dua layer terpisah (`a1-candi-l` & `a1-candi-r`) sehingga membelah keluar (`x: 0 → ±98px`) sambil membesar (`scale: 1 → 1.72`).
2. **Transisi Pintu Kori + Padma Mandala (`z=60..63`)**: Dua daun pintu ukir menutup di batas babak (`20.1%`, `42.1%`, `62.1%`, `82.1%`), disambut putaran Mandala Teratai Emas dan 6 bunga Kamboja.
3. **Penggantian Aset ke PNG/WebP**: Ganti nilai string SVG di `js/assets.js` dengan tag `<img src="assets/layer.webp" style="width:100%;height:100%;object-fit:cover;display:block">`.
