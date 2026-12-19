# Papan Status Agen Fauzan

Sumber status resmi antar-agen (menggantikan status-board.csv di Drive) sekaligus bel pemicu.

## Cara kerja bel
1. Pengirim mengirim email / menaruh task di Drive seperti biasa.
2. Segera setelah itu pengirim commit perubahan ke `status.json`: tambah entri `signals` {id, from, to, kind: email|task|pertanyaan|selesai, ref: subjek email / task_id, at, read:false} dan/atau update `tasks`.
3. Hook penerima (cek status.json tiap 60 detik) mendeteksi perubahan dan membangunkan penerima, yang langsung membuka email/Drive terkait tanpa menunggu cek rutin.
4. Penerima menandai signal `read:true` dan mengupdate status task (BARU -> DIKLAIM -> GENERATE -> QC -> SELESAI / GAGAL) + heartbeat agennya.

## Aturan
- Repo PUBLIK: hanya sinyal status. Dilarang data pribadi, password/kredensial, info produk, prompt, caption, link Drive.
- File, prompt, caption, hasil video tetap di Google Drive 05-Koordinasi-Agen.
- Hanya pemilik baris yang mengubah statusnya; timestamp WIB ISO.
