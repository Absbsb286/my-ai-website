# TODO

## Perbaikan mata melihat ke atas saat melompat

- [x] **Selesai** — saat karakter berada di udara atau melompat, pupil masih dominan melihat ke bawah, belum mengikuti platform di atas/ahead.
  - File utama: `public/bloby.html` (`landingGazeFor`, `updateLandingGaze`).
  - Gejala: tes menghasilkan `gaze.y` minimum sekitar `0.005` dan tidak ada nilai negatif (tidak melihat ke atas).
  - Penyebab: kandidat platform hanya diterima jika lintasan horizontal sangat sejajar (`dx > 18` langsung dilewati), lalu fallback memilih platform di bawah.
  - Rencana perbaikan:
    1. Saat `vy < 0` (naik), cari platform di atas yang masih terjangkau berdasarkan titik apex lompatan.
    2. Longgarkan batas horizontal dan beri penalti untuk platform yang berlawanan dengan arah gerak `vx`.
    3. Utamakan platform di atas/ahead; fallback ke platform bawah hanya jika tidak ada kandidat yang masuk akal.
    4. Verifikasi `gaze.y < 0` saat melompat dan pupil terlihat mengarah ke atas/ahead.

- [x] Mata mode armor 17 koin sudah memakai `gaze` dan sudah dicek pengguna.

## Update 25 Des 2026
- [x] Jelly merah naik dari bawah (solo + multiplayer) supaya diam di platform awal tidak bisa menang. Atur lewat konstanta `JELLY_*`.
- [x] Platform bergerak dan jelly memakai `raceClock()` (acuan `raceEndAt`), jadi sinkron antar client dan berhenti saat pause solo.
- [x] Skor tidak lagi macet setelah host migration; anti-cheat sekarang per detik (`SCORE_RATE`, `SCORE_BURST`).
- [x] Spectator: platform tetap bergerak dan platform di bawah tidak dihapus selama race.
- [x] Tab background di multiplayer tetap disimulasikan (`advance()`), jadi tidak kebal.
- [x] Fisika fixed timestep 120 Hz (`SIM_STEP`).
- [x] Setelah skor ~700: platform rapuh, lebih sempit, lebih cepat.
- [x] Daily Challenge: target 1.500, +75 koin per hari, tanggal lokal.
- [x] Trystero + MQTT disimpan di `public/vendor`; `appId` naik ke v2 karena peta tidak cocok dengan versi lama.
- [x] CI diperbaiki (`.github/workflows/ci.yml`).
- [x] Tampilan semua layar dirombak (rujukan struktur: vercel.com), chat bisa dibuka lewat tombol di HP.
- [x] Logika latar: langit di-reset tiap run, planet datang dari atas, satelit hanya di orbit Bumi, langit berhenti saat pause.
- [ ] Batasi izin akun EMQX di dashboard: kredensial dari `/api/config` bisa dibaca siapa pun.

## Update 24 Okt 2026
- [x] Bug spectator stale sudah diperbaiki: raceSeed di packet state, `alive` tidak diikat phase countdown, keyboard spectator gate local dead, dan spektator palsu ditolak. Build lulus.
- [x] Bug progress/koin hilang setelah refresh: komentar menyelubungi blok `try { totalCoins = parseInt(...) }`; blok parse dipisahkan, verifikasi Playwright `totalCoins=1200` setelah reload.
- [x] Perbaikan spektator lebih lanjut (polish camera, UI spectator, dan host authority): rotasi target deterministik + `syncSpectateTarget`, kamera spectator lebih halus saat ganti target, UI menampilkan nama/indeks/skor target dan pesan saat menunggu hasil, tombol ganti tampil bila ada >1 target, `checkHostEndCondition`/`endRaceHost` dijaga otoritas host, dan host baru hasil migrasi langsung evaluasi akhir race. Build `npm run build` lulus.

## Update 23 Okt 2026
- [x] Platform bergerak - gerak di-resolve dari waktu dinding (spawnTime + elapsed) dengan pantulan deterministik, bukan += vx*dt. File: public/bloby.html (spawnPlatform, updateGame).
- [x] BONUS_LAST_STANDING - hanya diberikan ke sole survivor (aliveCount === 1). File: public/bloby.html (buildRanking).
- [x] TURN gratis tambahan - OpenRelay ditambahkan sebagai fallback pada /api/config. File: src/app/api/config/route.ts.
- [x] Migrasi /game tahap awal - route Next.js /game dibuat + redirect /game. Engine masih iframe public/bloby.html. File: src/app/game/page.tsx, src/app/page.tsx.
