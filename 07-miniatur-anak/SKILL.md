# Miniatur Anak

## What this skill does

- Buat video miniatur handmade 3D vertikal untuk anak-anak, siap generate di Kling, Google Flow, atau Muse video.
- Satu video = satu benda / satu pekerjaan, 30-60 detik, warna cerah, suara jelas, langkahnya gampang ditebak anak.
- Jaga karakter kendaraan, warna, ukuran, dan gaya visual tetap sama di setiap episode, supaya anak langsung kenal.
- Formatnya belajar dari Warung Kopi Prety v5: video dibuat hidup dan bisu dulu di shot lebar, narasi ditambah belakangan di editing (TTS + SRT), jangan dibakar subtitle di video AI.
- Ini NARATOR SAJA, bukan dialog. Tidak ada percakapan antar karakter, tidak ada suara per karakter. Satu suara narator yang ramah, menjelaskan apa yang terjadi, menghitung, dan menyebut warna.

## Target penonton

- Anak usia 3-8 tahun, dan orang tua yang nonton bareng.
- Bahasa Indonesia sederhana, kalimat pendek, satu ide per kalimat.
- Selalu ada hitungan, warna, atau suara di setiap episode, misalnya: hitung bata 1, 2, 3, sebut warna atap, tiru suara Beko.
- Aman untuk anak: tidak ada yang menakutkan, tidak ada kecelakaan, tidak ada yang marah-marah. Semua selesai dengan senang.

## Locked character sheet

- Pakai deskripsi persis di bawah ini di setiap prompt gambar dan video, kata per kata sebisa mungkin, supaya karakter tidak berubah.
- Jangan ganti warna, bentuk, atau suara karakter di tengah seri.

- Beko, excavator kuning, handle @beko_kuning. Excavator mini kuning cerah, bucket besar di depan, roda rantai hitam, mata ramah di kaca depan, suara "brum-brum". Dia yang menggali, mengangkat, dan memindah. Pemimpin tim.
- Moli, truk molen oranye, handle @moli_molen. Truk molen mini oranye, drum molen putih yang berputar pelan, suara "ngeng-ngeng". Dia yang membawa semen.
- Dampi, dump truck merah, handle @dampi_truck. Dump truck mini merah, bak belakang bisa naik-turun, suara "tut-tut". Dia yang membawa bata dan pasir.
- Kiko, crane mini biru, handle @kiko_crane. Crane mini biru muda, kait kuning, suara "kring-kring". Dia yang mengangkat atap dan jendela ke tempat tinggi.
- Rubik, kubus warna, handle @rubik_warna. Kubus Rubik mini 3x3, sisi merah, kuning, biru, hijau, oranye, putih. Tidak bicara, tapi berputar dan berubah bentuk jadi benda lain.

## Visual style

- Bright 3D animation, Pixar-style, detailed, cinematic lighting, warna cerah dan jenuh, vertikal 9:16.
- Miniatur handmade yang kelihatan beneran dibuat tangan: bata mini, semen, pasir, kardus, kayu, rumput mini, pohon mini, air resin.
- Selalu ada tangan manusia dewasa di frame sesekali, untuk menunjukkan skala miniatur itu kecil.
- Kamera: macro, rendah, pelan. Awal dari atas saat membangun, lalu rendah dari samping saat selesai, lalu slow push-in ke reveal.
- Reveal selalu pakai cahaya: lampu LED kecil di jendela rumah, lampu jalan mini, atau matahari pagi.
- Jangan pakai 2D anime. Jangan pakai gaya realistis seperti foto manusia. Tetap 3D Pixar yang cerah.

## Format episode

- Satu episode 30-60 detik, 8 scene x 5 detik = 40 detik (model di `references/episode-01.md`).
- Video AI dibuat BISU dan HIDUP dulu: shot lebar / medium, kendaraan bergerak, tangan bekerja, tidak ada dialog di video, tidak ada subtitle dibakar di video.
- Narasi ditambah di editing: SATU suara narator saja (TTS satu suara yang ramah dan jelas), subtitle dari file SRT (ejaan harus benar, tanpa nama pembicara, karena hanya narator).
- Jangan bikin dialog antar karakter. Beko, Moli, Dampi, Kiko, dan Rubik tidak bicara. Suara mereka hanya efek suara kendaraan: brum-brum, ngeng-ngeng, tut-tut, kring-kring.

## Efek suara (SFX)

- Narator saja tidak cukup, bos. Setiap scene wajib ada efek suara, supaya anak betah nonton dan tahu apa yang terjadi tanpa lihat subtitle.
- Aturan: 1 scene = 1 SFX utama + 1 SFX kecil kalau perlu. SFX masuk di detik yang sama dengan aksinya, bukan telat.
- Volume: narator paling keras, SFX di bawah narator tapi masih jelas, musik latar paling pelan.
- Sumber SFX: skill 05-openverse, cari pakai kata Inggris, pilih CC0 dulu baru CC-BY, jangan pakai NC / ND. Simpan nama file, lisensi, dan link attribution-nya di file episode.
- SFX wajib per kendaraan / aksi:
  - Beko jalan / gali: engine rumble pelan + bucket scrape (suara keruk tanah), kata kunci Openverse: "excavator engine", "digging sand", "metal bucket scrape"
  - Moli molen: drum berputar (rotating drum / cement mixer), kata kunci: "cement mixer", "mixer drum rotating"
  - Dampi dump: klakson "tut-tut" + bak turun (hydraulic dump), kata kunci: "truck horn", "dump truck hydraulic"
  - Kiko crane: kring-kring + winch / katrol naik, kata kunci: "crane bell", "winch pulley"
  - Bata disusun: "tok-tok" kayu / bata ketemu bata, kata kunci: "wood block knock", "brick stacking"
  - Air kolam: "plup" + gemericik, kata kunci: "water splash small", "water pouring"
  - Lampu nyala: "klik" + ding lembut, kata kunci: "light switch click", "soft chime"
  - Selesai / reveal: fanfare kecil anak-anak, 2-3 detik saja, kata kunci: "kids celebration fanfare", "happy chime"
- Musik latar: 1 lagu saja per episode, ceria, tempo pelan, tanpa vokal, cari di Openverse: "happy ukulele kids", "playful piano kids". Musik mulai pelan di Scene 1, naik sedikit di reveal, lalu selesai bareng video.
- Setiap 4-5 detik ada langkah baru: gali, cor, susun, pasang, cat, nyalakan lampu, reveal.
- Struktur 8 scene: 1) perkenalan benda / masalah, 2) Beko mulai kerja, 3) teman datang bantu, 4) proses utama, 5) masalah kecil yang lucu, 6) selesai dibangun, 7) reveal lampu / kolam / taman, 8) title card + ajakan.
- Akhiri setiap episode dengan pertanyaan A vs B untuk anak, misalnya: "Besok Beko bangun apa? A. Sekolah B. Jembatan". Pemenang vote jadi episode berikutnya. Jangan karang pemenang.

## Seri yang bisa jalan terus

1. **Beko Bangun Rumah** — tiap episode 1 rumah beda: rumah bata, rumah pohon, rumah salju, sekolah, toko roti.
2. **Tebak Kendaraan** — 1 kendaraan per video, suara dulu, baru kendaraannya muncul.
3. **Rubik Jadi Apa?** — Rubik / balok warna disusun jadi 1 benda per video: mobil, rumah, pesawat, kapal.
4. **Kota Mini** — rumah + jalan + Beko + mobil, dibangun 1 bagian per episode.

## Caption template

- Judul: MINIATUR ANAK, EPISODE NN — [JUDUL BESAR].
- Cerita singkat 2-3 kalimat, sebut warna dan hitungan yang ada di video.
- Tanya A vs B, ajak anak jawab di komentar, tambah hashtag #miniatur anak #beko #mainananak #belajarsambilbermain.
- Jangan sebut handle palsu sebagai follower beneran. Pakai handle karakter di atas, atau handle asli yang dikasih user.

## Make a new episode

- Tanya user: nomor episode, pemenang vote episode lalu, dan benda / kendaraan apa yang mau dibangun.
- Kalau user tidak kasih pemenang, tanya dulu. Jangan karang pemenang.
- Bangun 8 scene dari pemenang itu, jaga semua deskripsi karakter tetap sama, dan tulis captionnya.
- Sediakan: script 8 scene, prompt video bisu per scene, file SRT, dan pesan copy-paste untuk Ricard / Muse baru.
- Simpan file episode sebagai `miniatur-anak-episode-NN.md` di workspace, supaya episode berikutnya bisa lanjut dari situ.

## Generate the video without wasting credits

- Buat satu scene sebagai satu klip 5 detik dulu, jangan 10 detik di percobaan pertama. Klip 10 detik bikin bentuk kendaraan gampang berubah.
- Pakai image to video di Kling, atau text to video di Flow / Muse video kalau tersedia, dengan gambar referensi karakter kalau tool-nya mendukung.
- Buat Scene 1 dulu. Lanjut hanya kalau bentuk Beko dan teman-temannya konsisten.
- Chain scene: pakai last frame scene sebelumnya sebagai first frame scene berikutnya, plus deskripsi karakter yang sama persis.
- Kalau bentuk berubah, regenerate scene itu dengan prompt yang sama. Jangan ubah prompt untuk memperbaiki hasil generate yang jelek.
- Rencanakan 8 klip x 5 detik untuk satu episode (40 detik). Generate per batch 6, karena batas 6 video per pesan.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- Skill yang sudah ada dan kepake bareng skill ini: 02-muse-video-prompt-skill (prompt video), 03-videoediting (ffmpeg, rakit + subtitle), 05-openverse (musik / SFX gratis), 06-remotion (rakit video pakai kode), 04-instagram-agent-skill (posting + caption).
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
