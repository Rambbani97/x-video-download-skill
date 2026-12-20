---
name: x-video-download
description: Download video files from X (Twitter) posts and fetch free X/social data via Monid. Use when the user shares an x.com link and wants the video, or asks to find X posts/videos on a topic.
---

# X Video Download + Monid Free Data

Dibangun dan terverifikasi 21 Des 2026 (download satyaXBT 40 detik, 5,5 MB, sukses).

## Download video dari post X

1. Pastikan yt-dlp ada: `yt-dlp --version`. Bila hilang (VM replacement): `pip install --break-system-packages yt-dlp`.
2. Unduh ke `~/workspace/x-videos/`:

```
cd ~/workspace/x-videos && yt-dlp --no-warnings -o "<author>-%(id)s.%(ext)s" "<url-post>"
```

3. Verifikasi: `ffprobe -v error -show_entries format=duration,size -of default=noprint_wrappers=1 <file>`.
4. Kirim file ke user sebagai lampiran `![...](sandbox://workspace/x-videos/<file>)` dengan durasi + ukuran.

Catatan kegagalan yang sah (laporkan apa adanya, jangan retry buta):
- "No video could be found in this tweet" / "No video formats found" → post tidak berisi video.
- "Unsupported URL: .../i/article/..." → post artikel X, bukan video.
- URL dengan suffix `/video/1` dan parameter `?a=...&s=19` aman dipakai; buang suffix-nya juga boleh.

## Cari post/video X via Monid (gratis)

Connector: `custom.monid` (baca CONNECTOR.md-nya). Helper:

```
python3 ~/workspace/custom-connectors/custom.monid/bin/monid.py discover "<query>"
python3 ~/workspace/custom-connectors/custom.monid/bin/monid.py inspect "sft#/free/x/search"
python3 ~/workspace/custom-connectors/custom.monid/bin/monid.py run "sft#/free/x/search" '{"body":{"query":"<kata kunci>","limit":10}}' 0
```

- Endpoint gratis X: `sft#/free/x/search` (keyword via Google, bukan search X; dukung `after:YYYY-MM-DD`), `sft#/free/x/profile`, `sft#/free/x/replies`.
- Hasil search hanya metadata post (id, url, author, text, likes, comments, reposts, views) — tidak ada URL file video. Untuk file video, ambil `url` post-nya lalu pakai jalur yt-dlp di atas.
- Selalu maxCost 0. Run berbayar hanya dengan nominal eksplisit user.
- Limit pool sft: 50/jam, 200/hari bersama semua tool sosial sft per workspace.

## Alur gabungan "ambil video dari X soal <topik>"

1. Monid search topik → daftar post.
2. Coba yt-dlp pada post teratas; post tanpa video gagal cepat, lanjut ke berikutnya (maks 3 percobaan sebelum lapor).
3. Kirim video pertama yang berhasil + sebut post sumbernya.
