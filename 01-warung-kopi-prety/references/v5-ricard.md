# Pesan buat Ricard — Episode 1 v5: video hidup bisu + dialog di-edit

Copy-paste pesan di bawah ini ke Ricard. Kirim bareng gambar avatar Prety kalau dia minta lagi.

---

Jalankan skill warung_kopi_prety, muse-video-prompt-skill, dan videoediting.

Bikin ulang Episode 1 Warung Kopi Prety — PELANGGAN PERTAMA, versi v5. Jangan pakai v4 close-up, jangan pakai v3, jangan pakai narasi v1. Video v4 diabaikan.

File acuannya: episode-01-v5.md dan episode-01-v5.srt — pakai itu.

LANGKAH 1 — Video bisu, hidup, 8 scene x 5 detik = 40 detik
- Gaya: Bright 3D animation, Pixar-style, detailed, cinematic lighting, vertical 9:16. Bukan 2D anime.
- Shot: wide / medium shot, karakter jalan, gerak, saling liat, warung rame. Bukan close-up muka doang.
- Video BISU: jangan ada suara dialog, jangan ada subtitle / teks di dalam video. Suara dan subtitle ditambah belakangan pas editing.
- Prompt tiap scene ada di episode-01-v5.md, pakai persis.
- Muka Prety: Scene 1 pakai gambar avatar Prety sebagai referensi. Scene berikutnya pakai frame terakhir scene sebelumnya + avatar. Rian, Mbak Sari, Budi: pakai frame pertama mereka muncul sebagai referensi, jangan ganti jadi manusia asli.
- Batch: Scene 1-6 dulu, lalu Scene 7-8 (batas 6 video per pesan).

LANGKAH 2 — Suara dialog (TTS, suara beda-beda)
- Satu kalimat, satu file audio. Bahasa Indonesia.
- Prety: perempuan muda ceria. Rian: laki-laki muda santai. Mbak Sari: ibu-ibu ramah. Budi: laki-laki tegas. Vio: "Meong!" sebagai sound effect pendek.
- Daftar dialog dan waktunya ada di episode-01-v5.srt dan episode-01-v5.md.

LANGKAH 3 — Editing pakai ffmpeg (skill videoediting)
- Gabung 8 klip bisu jadi 1 episode 40 detik.
- Tempel audio dialog di detik yang pas sesuai SRT.
- Bakar subtitle dari episode-01-v5.srt, ejaan sudah benar, ada nama yang ngomong.
- Tambah teks voting A vs B di kartu judul Scene 8, ejaan PELANGGAN harus benar.
- Kirim video hasil edit ke Prety buat dicek, sebelum posting.

Contoh perintah gabung (sesuaikan nama file):
ffmpeg -i scene1.mp4 -i scene2.mp4 -i scene3.mp4 -i scene4.mp4 -i scene5.mp4 -i scene6.mp4 -i scene7.mp4 -i scene8.mp4 -filter_complex "[0:v][1:v][2:v][3:v][4:v][5:v][6:v][7:v]concat=n=8:v=1:a=0[v]" -map "[v]" episode01-silent.mp4
ffmpeg -i episode01-silent.mp4 -i dialog-mix.wav -vf subtitles=episode-01-v5.srt -c:a aac episode01-final.mp4
