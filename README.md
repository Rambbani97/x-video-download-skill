# X Video Download — AI Agent Skill

Skill untuk AI agent: mengunduh file video dari post X (Twitter) dan mencari post X secara gratis.

## Isi

- Download video dari post X memakai `yt-dlp` (guest token, tanpa login X)
- Pencarian post X gratis lewat [Monid](https://monid.ai) endpoint `sft#/free/x/search` (maxCost 0)
- Alur gabungan: cari post bertopik tertentu → unduh videonya

Detail lengkap ada di [SKILL.md](SKILL.md).

## Contoh cepat

```bash
pip install yt-dlp
yt-dlp -o "%(id)s.%(ext)s" "https://x.com/<user>/status/<id>"
```

Dibangun dan terverifikasi 21 Desember 2026.
