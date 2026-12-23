# Brief — Smallest Log Timing Extractor (make.fun)

Ditulis oleh Milo (sesi utama autopilot) 23 Des 2026 berdasarkan ATURAN
AUTOPILOT user 30 Nov 2026: cek berkala make.fun, langsung ikut bounty
coding/game gratis tanpa konfirmasi, kecuali syarat khusus; bounty berbayar
dilewati otomatis.

## Bounty
- "Smallest Log Timing Extractor" — prize $2, 1 tempat, kode terkompresi
  terkecil yang lolos semua hidden test menang.
  Slug: `u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34`
  URL: https://make.fun/bounty/u-hazel-marten-61-8892-smallest-log-timing-extractor-2f77fd34
- Deadline: **24 Des 2026 09:00 WIB**.
- Entry fee: TIDAK ADA (quota API 23 Des ~07:25 WIB: entry_fee null,
  can_submit=true, entries_made=0).

## Tugas (dari RULES kit)
- main.py Python 3.13 stdlib saja. BUKAN stdin/stdout: baca satu file
  /input/<id>.in (hormati MAKEFUN_INPUT_DIR), tulis /output/<id>.out
  (hormati MAKEFUN_OUTPUT_DIR).
- Per baris, `took=` muncul paling banyak sekali. Nilai yang dihitung:
  `took=` langsung diikuti 1-30 digit, langsung diikuti `ms` huruf kecil.
  Di mana pun posisinya di baris (mytook=25ms dan req.took=25ms ikut).
  Selain itu nol: satuan lain, spasi, tanda, desimal, eksponen, hex,
  took=ms tanpa digit, huruf besar Took=/TOOK=, took:5ms, latency=40ms.
- Jumlah semua nilai (bisa 30 digit, big int), tulis desimal tanpa
  pemisah/satuan + LF. Contoh kit: ex1=12, ex2=35, ex3=0, p1=47,
  p2=123456789012345678901234567922.
- Batas: 20.000 baris x 500 char, cap 4 detik per test, satu test CRLF,
  baris terakhir boleh tanpa line end, test boleh hanya baris kosong.
- Karena yang dinilai ukuran terkompresi: golf main.py sekecil mungkin
  sambil tetap benar di semua kasus tepi di atas; uji contoh kit +
  kasus tepi sendiri (31 digit, took=007ms, CRLF, kosong).

## Pipeline
- Repo BARU `Mulyana01/log-timing-entry`, commit PERTAMA brief ini saja;
  commit final = folder build termasuk .makefun/owner.json.
- README 3 badge live slug ini + repo ini. About: homepage URL bounty +
  topic makefun, sebelum submit.
- Bundle --mcp none --provider meta --effort default + --muse-usage JSONL
  + --prompt-file + --redact; check + grade-local; submit kit CLI
  --keypair --bundle; catat submission id + checks; update Dashboard + log.
- Batas: tidak ada biaya apa pun; fee muncul = BERHENTI. Keypair tak dicetak.
