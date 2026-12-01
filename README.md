# checkers-4kb-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/workspacekholik/checkers-4kb-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/workspacekholik/checkers-4kb-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

> Catatan: nama repo proposal `checkers-4kb-engine` — parent boleh menggantinya saat membuat repo GitHub.

Engine catur dam (English draughts, 8x8) dalam satu file `main.py` (3.892 byte,
payload terkompresi base85 + `exec`, sesuai aturan kompetisi). Python 3.13 stdlib
saja, deterministik, tanpa model call, tanpa random.

## Arsitektur

- **Bitboard 32-square** (Python `int`) untuk 4 jenis bidak (man/raja hitam/putih).
- **PVS alpha-beta + transposition table + quiescence** (hanya tangkapan) +
  **iterative deepening** sampai depth 12, dengan **budget node tetap 12.000
  langkah** (bukan jam — replay final identik).
- **Move ordering**: hash move TT, tangkapan, killer moves, history heuristic;
  **LMR** untuk langkah tenang; **root move reordering** antar iterasi.
- **Evaluasi**: material (man 100, raja 130) + piece-square table +
  **trade term** (lebih suka tukar bidak saat unggul material) — skor
  kemenangan dikurangi per ply (menang cepat = lebih banyak spare plies).
- **Aturan draw dimodelkan di search**: 40 ply tanpa tangkapan = draw (0),
  sesuai aturan kompetisi; TT key menyertakan hitungan quiet-ply.
- **Langkah terpaksa** (satu-satunya langkah legal) dimainkan langsung tanpa
  search, menghemat budget node.

## Hasil lokal (7 practice instance, seed tetap)

| Trial | Elo | W-D-L |
|------:|----:|-------|
| 0 | 1.076 | 2-18-4 |
| 1 | 1.102 | 3-18-3 |
| 2 | 1.003 | 7-13-4 |
| 3 | 1.026 | 5-12-7 |
| 4 | 1.009 | 2-14-8 |
| 5 | 1.016 | 3-12-9 |
| 6 | 975 | 1-15-8 |
| **rata-rata** | **~1.030** | |

Determinisme terverifikasi: trial yang sama dijalankan 2x dengan seed house
yang sama menghasilkan 24 game yang identik langkah demi langkah.
Move generation terverifikasi: 20.000 posisi acak cocok dengan implementasi
independen, dan 107 posisi game nyata cocok dengan `legal_moves` env.
Kecepatan: ~170.000 node/detik (VM lokal); waktu berpikir per trial ~77 detik
lokal (~296 detik bila server 3,86x lebih lambat — di bawah batas 360 detik).

## Cara jalan

Engine berbicara dengan environment lewat `$MAKEFUN_ENV_URL`:

```
MAKEFUN_ENV_URL=http://127.0.0.1:18080 python3 -P -s main.py
```

Protokol: `POST /game`, lalu `POST /move {"game": n, "move": "c3d4"}`.
