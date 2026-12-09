# Warung Kopi Prety — Bundle Skill Lengkap

Bundle buat bikin episode video sitkom vertikal **Warung Kopi Prety**, dari naskah sampai posting Instagram.

Tokoh utama: Prety, pemilik warung kopi kecil, rambut panjang bergelombang coklat kemerahan, crop top hitam, headphone silver, jeans biru, sama Vio, kucing ungu glowing.

Pelanggan warungnya dari followers. Follow = jadi pelanggan tetap. Alur panjangnya: warung kecil → warung rame → cabang kedua → Prety jadi pengusaha besar.

## Isi bundle

| Urutan | Folder | Buat apa | Sumber |
|---|---|---|---|
| 1 | `01-warung-kopi-prety/` | Naskah + prompt 4 scene + caption + voting A vs B. Ini skill kita sendiri. | Dibuat di chat ini |
| 2 | `02-muse-video-prompt-skill/` | Prompt video Muse, gabung 4 klip jadi 1 episode (stitching), cek konsistensi muka Prety pakai extract frame. | https://github.com/masonmosen/muse-video-prompt-skill |
| 3 | `03-videoediting/` | Edit video vertikal pakai ffmpeg: potong, grading, subtitle kata-per-kata, kartu judul. | https://github.com/blazerior/videoediting-claude-skill |
| 4 | `04-instagram-agent-skill/` | Reel, caption, posting, balas komen, hitung voting A vs B. Cuma 6 skill yang relevan yang dimasukin: ig-reel, ig-caption, ig-publish, ig-reply, ig-comment, ig-plan. | https://github.com/postzen-dev/instagram-agent-skill |
| 5 | `05-openverse/` | Musik, ambience warung kopi, sama efek suara gratis Creative Commons. Skill adaptasi, bukan copy repo utuhnya, karena repo Openverse itu aplikasi web besar. | https://github.com/WordPress/openverse |
| 6 | `06-remotion/` | Rakit video pakai kode: layout 9:16, transisi, caption, SFX, render. Cuma 5 skill relevan yang dimasukin: remotion-create, remotion-captions, remotion-markup, remotion-render, remotion-multimedia. | https://github.com/remotion-dev/skills |

Lisensi masing-masing repo ada di foldernya. Skill nomor 2, 3, dan 4 itu karya orang lain, bukan karya kita. Jangan hapus file LICENSE-nya kalau lo upload ulang ke GitHub.

## Cara pasang di akun Muse baru

1. Copy folder `01-warung-kopi-prety` ke `~/workspace/custom-skills/warung_kopi_prety/`
2. Copy folder `02-muse-video-prompt-skill` ke `~/workspace/custom-skills/muse_video_prompt/`
3. Copy folder `03-videoediting/videoediting` ke `~/workspace/custom-skills/videoediting/`
4. Copy tiap folder di `04-instagram-agent-skill/skills/ig-*` ke `~/workspace/custom-skills/` masing-masing, contoh `ig-reel`, `ig-caption`, `ig-publish`
5. Copy folder `05-openverse` ke `~/workspace/custom-skills/openverse_media/`
6. Copy tiap folder di `06-remotion/skills/remotion-*` ke `~/workspace/custom-skills/` masing-masing
7. Di chat baru, bilang: `jalankan skill warung_kopi_prety`, terus `Buatin Episode 2, yang menang A, pelanggan baru @nama1, @nama2`

Atau cara paling gampang buat GitHub: upload folder bundle ini utuh ke repo baru lo, terus di akun Muse baru download repo itu dan copy foldernya seperti di atas.

## Peringatan jujur, baca dulu

- **Nomor 2 itu aslinya bahasa Mandarin.** SKILL.md-nya nulis semua jawaban harus bahasa Mandarin Sederhana, dan dialog default-nya Mandarin Taiwan. Di Muse baru, lo harus bilang dulu: `jawab pakai Bahasa Indonesia, voiceover Prety Bahasa Indonesia, jangan pakai Mandarin`. Kalau nggak, dia bakal jawab Mandarin. Yang kepake dari skill ini itu workflow-nya: prompt 6 bagian, stitching, sama extract frame buat cek muka Prety.
- **Nomor 3 butuh ffmpeg terinstall di PC.** Di Muse, skill ini jadi panduan langkah edit. Render benerannya jalan di PC lo, atau lo ikutin langkahnya di CapCut. Jangan harap Muse bisa nge-render video sendiri.
- **Nomor 4 butuh akun Instagram Business atau Creator** (ganti gratis di aplikasi), dan postingnya lewat PostZen. Free plan-nya 2 akun. Buat hitung voting, yang kepake itu ig-comment + ig-reply, bukan cuma ig-publish.
- **Nomor 5 itu API, bukan repo yang di-copy.** Gue nggak copy repo Openverse utuhnya karena itu aplikasi web besar. Yang ada di bundle itu skill adaptasi pakai API `api.openverse.org`, dan udah gue tes: cari `coffee shop` dapat 201 hasil audio, termasuk "Coffee Shop Ambience.wav" lisensi CC-BY 4.0. Selalu cek lisensi, CC0 dulu, baru CC-BY dengan atribusi.
- **Nomor 6 butuh Node.js dan Remotion terinstall di PC.** Di Muse, skill ini jadi panduan kode buat rakit video. Render benerannya jalan di PC lo, sama kayak nomor 3.
- **Skill di sini itu panduan teks, bukan software yang ke-install otomatis.** Muse jadi ngerti langkahnya, bukan jadi bisa nge-render atau nge-posting sendiri tanpa lo.

## Alur kerja lengkap

1. `01-warung-kopi-prety` — bikin Episode N, 4 scene, prompt, caption
2. `02-muse-video-prompt-skill` — generate 4 klip, gabung, cek frame Prety
3. `05-openverse` — cari musik ambience warung kopi + SFX, cek lisensi
4. `03-videoediting` atau `06-remotion` — subtitle kata-per-kata, kartu judul, export 9:16. Pilih salah satu, jangan dua-duanya sekaligus.
5. `04-instagram-agent-skill` — posting reel, balas komen, hitung voting A vs B, pemenangnya jadi Episode N+1
