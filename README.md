# animation-render

Lab animasi & video penjelas 3D (Blender EEVEE) yang dirender di **GitHub Actions**.
Bahasa video: **Indonesia**.

Repo ini berisi skill `3d-explainer-videos` (versi Indonesia + render GitHub):

- `SKILL.md` — ringkasan skill
- `MASTER_PROMPT.md` — alur kerja STEP 0-15 (bahasa Indonesia)
- `references/` — panduan detail (workflow, script, topik, dunia Blender, suara, render, gaya,
  install, dan `09_GITHUB_ACTIONS.md`)
- `code/tools/` — tool Python (new_project, blender launcher, composite, make_sfx, mix_sfx,
  contact_sheet, dll)
- `code/examples/` — dua contoh video jadi untuk template (`03_tilapia_aeration`,
  `02_bubong_bagyo`)
- `code/projects/` — folder proyek video baru

## Cara render di GitHub Actions

Buka tab **Actions** → workflow **Render Video** → **Run workflow**, isi:

| Input | Keterangan |
|---|---|
| `project` | path folder proyek, mis. `code/projects/01_topik` atau `code/examples/03_tilapia_aeration` |
| `mode` | `stills` (beberapa frame PNG) / `preview` (360x640 → MP4 540x960) / `hd` (720x1280 → MP4 1080x1920) |
| `stills` | untuk mode `stills`: daftar detik dipisah koma, mis. `1.5,40,95` |
| `tag` | opsional: nama versi output, mis. `preview_v1` atau `v1` |

Hasil render:

- **Artifact** `render-<run_id>-<mode>` di halaman run Actions
- Branch **`renders`** → `runs/run<N>_<mode>/...` (bisa diakses langsung via raw.githubusercontent.com)

## Struktur satu proyek

```
code/projects/NN_topik/
  NOTES.md
  script_marked.txt   script dengan marker [hook] [p1] [f1] ...
  script_vo.txt       teks untuk suara (tanpa marker)
  blender/set_build.py  bangun dunia 3D dari kode
  blender/shots.py      animasi + kamera mengikuti waktu kata
  overlays.py         caption kuning + pill label
  sfx_cues.py         cue sound effect
  audio/              take1.mp3, vo.wav, vo_words.json, sfx/
  out/                frames, stills, scene .blend (tidak di-commit)
  versions/           preview_v1, preview_v2, v1 ... (tidak pernah dihapus)
```

## Catatan

Video penjelas 3D ini informasi umum. Untuk pekerjaan nyata (listrik, bangunan, kesehatan, uang),
ikuti profesional berlisensi.
