---
name: 3d-explainer-videos
description: Bikin video pendek penjelas 3D vertikal "Kalau... Tapi... Makanya..." (YouTube Shorts, TikTok, Reels; 30 dtk sampai 3 mnt) untuk niche APA SAJA - rumah, air, listrik, mesin, pertanian, hewan, masakan, gadget, tubuh, sains, uang, keselamatan - dirender di Blender EEVEE lewat skrip Python (tanpa klik, tanpa model unduhan), dengan x-ray cutaway, nama channel di properti, animasi mengikuti waktu kata, caption satu kata, pill label, suara AI atau sendiri, sound effect dan mix terukur. Bahasa video: INDONESIA. Render dilakukan di GitHub Actions (repo `animation-render`), bukan di HP. Preview dulu, HD hanya setelah user setuju. Pakai saat user meminta video penjelas 3D problem-ke-solusi, atau saat master prompt 3D Explainer Videos ditempel.
---

# 3D Explainer Videos (Blender, render di GitHub Actions, bahasa Indonesia)

Studio lengkap untuk video pendek penjelas 3D vertikal: masalah nyata, lalu solusinya, ditampilkan di dunia
low-poly cerah, dinarasikan dalam bahasa Indonesia. Semua gambar dibangun dan dianimasikan oleh skrip Python yang
dijalankan Blender headless; caption, label, dan suara ditambahkan oleh tool Python + ffmpeg kecil. Dua video contoh
sudah jadi (bahasa Taglish) sebagai template kerja.

## Penting untuk environment ini
- **Render TIDAK di HP.** Blender tidak ada di Android. Semua render dijalankan di **GitHub Actions** repo
  `ricjhh2-pixel/animation-render` (lihat `references/09_GITHUB_ACTIONS.md`).
- **Bahasa video & interaksi: INDONESIA.** Script, caption, pill, judul, deskripsi semuanya bahasa Indonesia
  (istilah teknis Inggris tetap dipakai sebagai istilah yang diajarkan, mis. "AERATION", "GROUNDING").
- Push file ke repo lewat MCP `github` (namespace `github`), lalu trigger workflow `render.yml`.

## Isi folder
| Path | Isi | Baca saat |
|---|---|---|
| `MASTER_PROMPT.md` | Prompt utama versi Indonesia (STEP 0-15) | Mulai |
| `references/01_WORKFLOW.md` | Seluruh proses + perintah, struktur folder, versi | Selalu pertama |
| `references/02_SCRIPT.md` | Formula script, jumlah kata, marker, ending loop mulus | Nulis script |
| `references/03_TOPICS.md` | Ide topik 13 niche + istilah Inggris yang diajarkan | Nawarin topik |
| `references/04_BLENDER_WORLD.md` | Bangun set dari kode: look, material, kit, x-ray, brand | Bangun gambar |
| `references/05_VOICE_SOUND.md` | Suara AI atau sendiri, word timing, SFX, level mix | Setelah script OK |
| `references/06_RENDER_FINISH.md` | shots.py (animasi ikut kata), still, preview, caption, HD | Animasi + finish |
| `references/07_STYLE.md` | Caption, pill, warna, kamera; bikin gaya sendiri | Overlay, restyle |
| `references/08_INSTALL.md` | Install lokal (Blender, Python, ffmpeg) - untuk laptop | STEP 0 |
| `references/09_GITHUB_ACTIONS.md` | **Cara render di GitHub Actions (dipakai di sini)** | Sebelum render |
| `code/tools/` | check_setup, blender launcher, new_project, transcribe, align_words, composite, make_sfx, mix_sfx, contact_sheet | Tiap langkah |
| `code/examples/03_tilapia_aeration/` | Contoh 2 menit: kolam, aerator, langit siang/malam, x-ray air | Template outdoor/air/mesin |
| `code/examples/02_bubong_bagyo/` | Contoh 2 menit: atap rumah kebal badai, x-ray struktur | Template rumah/struktur |
| `code/projects/` | Tempat video baru (satu folder per video) | Bikin |

## Cara kerja dengan user
Ikuti `MASTER_PROMPT.md` versi Indonesia. Singkatnya:
1. Jawab dalam bahasa Indonesia. Singkat, SATU pertanyaan per langkah.
2. Karena Blender ada di GitHub Actions, "cek setup" = cek `opencode mcp list` (github connected) dan tes workflow.
3. Topik -> durasi -> nama channel -> fakta (label RULE / COMMON PRACTICE / ROUGH GUIDE / MY ESTIMATE atau
   ATURAN / PRAKTIK UMUM / PERKIRAAN KASAR / TAKSIRAN SAYA) -> script dengan marker + ending loop mulus -> shot plan.
   Tunggu OK user setelah script dan setelah shot plan.
4. `code/projects/NN_topik/` dibuat dari contoh terdekat -> tulis `set_build.py` -> test stills (lihat sendiri
   gambarnya) -> suara -> word timing -> `shots.py` -> key stills -> render PREVIEW di GitHub Actions -> composite ->
   sound -> preview MP4 + contact sheet.
5. HD hanya setelah user bilang preview OK. Jangan hapus versi lama.

## Aturan terpenting
- Sesuatu terjadi TEPAT di kata yang menyebutnya (semua waktu dari `audio/vo_words.json`).
- Baris terakhir nyambung langsung ke hook, frame terakhir sama dengan frame pertama, supaya loop tak terasa.
- Nama channel ditulis di properti di dalam dunia 3D, bukan watermark melayang.
- Jangan mengarang angka; tandai estimasi sendiri ("Taksiran").
- Kamu tidak bisa mendengar audio: ukur (LUFS, dB di bawah suara) dan sebutkan momen yang perlu didengar user.
- Lihat sendiri setiap still dan contact sheet sebelum menunjukkan ke user; perbaiki yang gelap, kecil, tersembunyi.
- Render lama: selalu preview dulu, render panjang di background Actions, kabari perkiraan waktunya.
- Topik kesehatan, uang, hukum: info umum saja + baris "konsultasi ke profesional".
