# ✊✋✌️ Rock Paper Scissors

Game **Rock Paper Scissors** berbasis web yang bisa dimainkan lewat klik tombol maupun keyboard shortcut. Skor tersimpan otomatis dan ada mode Auto Play!

---

## 🎮 Demo & Tampilan

Buka file `index.html` langsung di browser — tidak perlu server atau instalasi apapun.

---

## ✨ Fitur

- **Klik tombol** untuk memilih batu, kertas, atau gunting
- **Keyboard shortcut** — tekan `R`, `P`, atau `S` langsung dari keyboard
- **Auto Play** — komputer bermain otomatis setiap 2 detik
- **Skor otomatis tersimpan** — pakai `localStorage`, skor tidak hilang walau browser ditutup
- **Reset skor** — tombol reset untuk mulai dari nol

---

## 🕹️ Cara Memainkan

1. Buka file `index.html` di browser (Chrome, Firefox, Edge, dll.)
2. Pilih gerakan kamu dengan **klik tombol** atau **tekan tombol keyboard**:

| Tombol Keyboard | Gerakan   |
|-----------------|-----------|
| `R`             | ✊ Rock    |
| `P`             | ✋ Paper   |
| `S`             | ✌️ Scissors |

3. Lihat hasilnya — menang, kalah, atau seri!
4. Klik **Auto Play** untuk membiarkan komputer bermain sendiri secara otomatis
5. Klik **Reset Score** untuk mereset semua skor

---

## 🗂️ Struktur File

```
rock-paper-scissors/
├── index.html                        ← Halaman utama game
├── 02-rock-paper-scissor-full.js     ← Logika game (JavaScript)
├── style.css                         ← Tampilan (CSS)
└── images/
    ├── rock-emoji.png
    ├── paper-emoji.png
    └── scissors-emoji.png
```

---

## 💻 Teknologi

- **HTML5** — Struktur halaman
- **CSS3** — Styling & tampilan
- **JavaScript (Vanilla)** — Logika game, keyboard event, localStorage

---

## 🧠 Cara Kerja

- Komputer memilih gerakan secara **acak** menggunakan `Math.random()`
- Hasil pertandingan ditentukan dengan logika `if/else`
- Skor disimpan di **`localStorage`** sehingga tidak hilang saat browser ditutup
- Mode **Auto Play** menggunakan `setInterval()` untuk berjalan tiap 2 detik

---

## 👤 Pembuat

Dibuat sebagai proyek belajar JavaScript.

*DISCLAIMER!!
    i made this README by AI. But all of the code in this RPS(Rock Paper Scissor) Project is done by only me and my mentor.