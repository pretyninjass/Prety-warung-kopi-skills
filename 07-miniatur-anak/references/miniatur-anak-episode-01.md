# Pesan buat Muse baru — Miniatur Anak Episode 1: Beko Bangun Rumah Mini

Copy-paste pesan di bawah ini ke Muse baru, sesudah dia `git pull` dan copy folder `07-miniatur-anak` ke `~/workspace/custom-skills/miniatur_anak/`.

---

Jalankan skill miniatur_anak, muse-video-prompt-skill, videoediting, dan openverse.

Bikin Episode 1 Miniatur Anak — BEKO BANGUN RUMAH MINI.

File acuannya: `07-miniatur-anak/references/episode-01.md` dan file SRT `episode-01-miniatur.srt` — pakai itu.

PENTING: Ini NARATOR SAJA, bukan dialog. Beko, Moli, Dampi, Kiko, dan Rubik TIDAK bicara. Tidak ada suara per karakter, tidak ada percakapan. Cuma satu suara narator yang ramah, plus efek suara kendaraan.

LANGKAH 1 — Video bisu, hidup, 8 scene x 5 detik = 40 detik
- Gaya: Bright 3D animation, Pixar-style, detailed, cinematic lighting, warna cerah, vertikal 9:16. Bukan 2D anime, bukan realistis kayak foto.
- Shot: wide / medium shot, kendaraan bergerak, tangan dewasa masuk frame sesekali buat nunjukin skala miniaturnya kecil. Bukan close-up doang.
- Video BISU: jangan ada suara, jangan ada subtitle / teks di dalam video. Narasi, SFX, dan subtitle ditambah belakangan pas editing.
- Prompt tiap scene ada di episode-01.md, pakai persis. Deskripsi karakter juga pakai persis, kata per kata:
  - Beko, excavator mini kuning cerah, bucket besar di depan, roda rantai hitam, mata ramah di kaca depan
  - Moli, truk molen mini oranye, drum molen putih yang berputar pelan
  - Dampi, dump truck mini merah, bak belakang bisa naik-turun
  - Kiko, crane mini biru muda, kait kuning
- Chain scene: Scene 1 dulu. Scene berikutnya pakai frame terakhir scene sebelumnya sebagai first frame, plus deskripsi karakter yang sama persis. Kalau bentuk kendaraan berubah, regenerate scene itu dengan prompt yang sama, jangan ubah promptnya.
- Batch: Scene 1-6 dulu, lalu Scene 7-8 (batas 6 video per pesan).

LANGKAH 2 — Narasi (TTS, SATU suara saja)
- Satu kalimat, satu file audio. Bahasa Indonesia, suara narator ramah dan jelas, anak 3-8 tahun bisa ngerti.
- Daftar narasi dan waktunya ada di episode-01.md dan episode-01-miniatur.srt:
  1. 0-5 detik: "Halo, teman-teman! Hari ini kita bangun rumah mini!"
  2. 5-10 detik: "Beko gali tanahnya dulu. Brum-brum!"
  3. 10-15 detik: "Moli datang bawa semen! Satu, dua, tiga!"
  4. 15-20 detik: "Dampi bawa bata merah. Kita susun satu-satu, ya!"
  5. 20-25 detik: "Ups! Batanya miring! Kita betulkan lagi."
  6. 25-30 detik: "Kiko angkat atap biru ke atas!"
  7. 30-35 detik: "Ada kolam biru dan pohon hijau di samping rumah!"
  8. 35-40 detik: "Rumah mini kita selesai! Besok bangun apa lagi?"

LANGKAH 3 — Efek suara (SFX, cari di Openverse, skill 05-openverse)
- 1 scene = 1 SFX utama, masuk di detik yang sama dengan aksinya.
- Volume: narator paling keras, SFX di bawah narator tapi jelas, musik paling pelan.
- Pilih CC0 dulu, baru CC-BY. Simpan nama file dan lisensinya.
- Per scene (kata kunci Openverse ada di episode-01.md):
  - Scene 1: engine Beko "brum-brum" pelan — "excavator engine"
  - Scene 2: bucket keruk tanah "srek-srek" — "digging sand"
  - Scene 3: drum molen "ngeng-ngeng" + semen dituang — "cement mixer"
  - Scene 4: bata "tok-tok-tok" 3x, pas narator hitung 1, 2, 3 — "wood block knock"
  - Scene 5: bata geser "srek", lalu "tok" pas lurus — "brick stacking"
  - Scene 6: kring-kring Kiko + katrol naik "wiiing" — "crane bell"
  - Scene 7: air "plup" + gemericik — "water splash small"
  - Scene 8: klik lampu "klik" + ding lembut + fanfare kecil anak-anak 2 detik — "light switch click"
- Musik latar: 1 lagu saja sepanjang video, ukulele ceria tanpa vokal, cari "happy ukulele kids", pelan di bawah narator.

LANGKAH 4 — Editing pakai ffmpeg (skill videoediting)
- Gabung 8 klip bisu jadi 1 episode 40 detik.
- Tempel audio narator + SFX + musik di detik yang pas sesuai SRT.
- Bakar subtitle dari episode-01-miniatur.srt, ejaan sudah benar, tanpa nama pembicara (narator saja).
- Title card Scene 8: MINIATUR ANAK — EPISODE 01 — BEKO BANGUN RUMAH MINI, ejaan harus benar.
- Kirim video hasil edit ke Prety buat dicek, sebelum posting. Cek: bentuk Beko dan teman-temannya konsisten, narasi pas waktunya, SFX nggak telat, subtitle ejaannya benar.

Contoh perintah gabung (sesuaikan nama file):
ffmpeg -i scene1.mp4 -i scene2.mp4 -i scene3.mp4 -i scene4.mp4 -i scene5.mp4 -i scene6.mp4 -i scene7.mp4 -i scene8.mp4 -filter_complex "[0:v][1:v][2:v][3:v][4:v][5:v][6:v][7:v]concat=n=8:v=1:a=0[v]" -map "[v]" episode01-silent.mp4
ffmpeg -i episode01-silent.mp4 -i narrator-mix.wav -vf subtitles=episode-01-miniatur.srt -c:a aac episode01-final.mp4
