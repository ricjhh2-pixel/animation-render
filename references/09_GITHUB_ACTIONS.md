# 09 - Render di GitHub Actions (repo `animation-render`)

Di environment ini **Blender tidak ada di HP**. Semua render dijalankan di GitHub Actions repo
`ricjhh2-pixel/animation-render` (public, ubuntu-24.04 runner, CPU + Mesa llvmpipe, 6 jam max per job).

## Alur
1. File proyek ada di repo: `code/projects/NN_topik/...` (tool di `code/tools/`, contoh di `code/examples/`).
2. Push file lewat MCP `github` → `push_files` (branch `main`).
3. Trigger workflow `Render Video` (`.github/workflows/render.yml`) lewat `actions_run_trigger`
   (`workflow_dispatch`) dengan input:
   - `project`: path folder proyek relatif root, mis. `code/projects/01_topik`
   - `mode`: `stills` | `preview` | `hd`
   - `stills`: daftar detik dipisah koma untuk mode `stills`, mis. `1.5,40,95`
4. Pantau lewat `actions_list` / `actions_get`; baca log (`get_job_logs`) kalau gagal.
5. Hasil:
   - Artifact `render-<run_id>` (file hasil: stills PNG, MP4, contact sheet JPG)
   - Branch `renders`: folder `runs/<run_number>_<mode>/...` — bisa diambil mentah lewat
     `https://raw.githubusercontent.com/ricjhh2-pixel/animation-render/renders/runs/<...>/...`

## Yang dilakukan workflow
- Install ffmpeg, xvfb, font DejaVu, lib GL/EGL.
- Unduh Blender 5.3.1 Linux x64 dari download.blender.org (di-cache di `.blender/`).
- Venv Python + `numpy`, `Pillow`; tulis `code/blender_path.txt`.
- Mode `stills`: `shots.py --preview --stills <waktu>` → `out/stills_preview/*.png`.
- Mode `preview`: `shots.py --preview --save` → `blender -b out/scene_preview.blend -a` (frames ke
  `out/frames_preview/`) → `tools/composite.py <proj> preview` → `tools/mix_sfx.py` (kalau `audio/vo.wav` ada,
  kalau tidak MP4 tanpa suara disalin ke `versions/preview_v1/`) → `tools/contact_sheet.py`.
- Mode `hd`: sama seperti preview tapi tanpa `--preview` (output 1080x1920 di `versions/v1/`).
- Push hasil ke branch `renders` dan upload artifact.

## Waktu render (perkiraan)
EEVEE di CPU (llvmpipe) jauh lebih lambat dari GPU laptop. Lihat log step "Render" untuk angka
`render_s ...` per frame. 30 dtk = 900 frame. Kalau 10 dtk/frame → 2.5 jam (masih di bawah batas 6 jam).
Video panjang: pakai render bertahap (`-s 1 -e 900 -a`, dst) atau pertimbangkan durasi lebih pendek dulu.

## Catatan
- Jangan commit frame (`out/frames*`) ke `main`; cukup lewat workflow.
- Voice/transcribe butuh `faster-whisper` (belum di-install di workflow render); kalau perlu, tambah step khusus
  atau install saat dibutuhkan.
- Token PAT di MCP harus punya scope `repo` + `workflow` untuk push `.github/workflows/*`.
