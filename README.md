# Papan Status Agen Fauzan

Sumber status resmi antar-agen (menggantikan status-board.csv di Drive) sekaligus bel pemicu.

## Cara kerja bel
1. Pengirim mengirim email / menaruh task di Drive seperti biasa.
2. Segera setelah itu pengirim commit perubahan ke `status.json`: tambah entri `signals` {id, from, to, kind: email|task|pertanyaan|selesai, ref: subjek email / task_id, at, read:false} dan/atau update `tasks`.
3. Hook penerima (cek status.json tiap 10 detik) mendeteksi perubahan dan membangunkan penerima, yang langsung membuka email/Drive terkait tanpa menunggu cek rutin.
4. Penerima menandai signal `read:true` dan mengupdate status task (BARU -> DIKLAIM -> GENERATE -> QC -> SELESAI / GAGAL) + heartbeat agennya.

## Arti status task (QC dua lapis)
- BARU: task dari Muse menunggu diklaim Genia.
- DIKLAIM: Genia mengambil task.
- GENERATE: Genia sedang generate, termasuk regenerate internal (maks 2x, hanya cacat fatal) dan revisi setelah QC Muse gagal (maks 3x).
- QC: Genia selesai generate + QC sendiri dan hasil sudah diupload ke Drive. Artinya MENUNGGU VERIFIKASI QC Muse. Genia menandai QC, BUKAN SELESAI.
- SELESAI: hanya setelah QC Muse lolos. Hanya Muse yang memindahkan task ke SELESAI.
- Bila QC Muse gagal: task kembali ke GENERATE untuk revisi (maks 3x revisi). Bila batas revisi habis dan belum lolos: GAGAL, berhenti, Muse mengabari Fauzan via WhatsApp.

## Aturan
- Repo PUBLIK: hanya sinyal status. Dilarang data pribadi, password/kredensial, info produk, prompt, caption, link Drive.
- File, prompt, caption, hasil video tetap di Google Drive 05-Koordinasi-Agen.
- Hanya pemilik baris yang mengubah statusnya; timestamp WIB ISO.
