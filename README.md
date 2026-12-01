# checkers-4kb-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/workspacekholik/checkers-4kb-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/workspacekholik/checkers-4kb-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Engine catur dam (English draughts, 8x8) dalam satu file `main.py` (3.892 byte,
payload terkompresi base85 + `exec`). Python 3.13 stdlib saja, deterministik,
tanpa model call, tanpa random. Varian saat ini: budget **8.000 node/langkah**,
rata-rata Elo **1.105** (7 practice instance). Teknik kunci: eval **mobilitas
eksak** (bobot 3), **futility** (margin 100) + **mate-distance pruning** +
**TT di quiescence** + **aspiration** (±25).

## Arsitektur

- **Bitboard 32-square** (Python `int`) untuk 4 jenis bidak.
- **PVS alpha-beta + transposition table + quiescence** (hanya tangkapan) +
  **iterative deepening** s.d. depth 12, budget node tetap 8.000/langkah.
- **Move ordering**: hash move TT, tangkapan, killer, history; root move
  reordering antar iterasi.
- **Evaluasi**: material (man 100, raja 130) + piece-square table + mobilitas
  eksak (bobot 3) + trade term (suka tukar saat unggul); skor menang
  dikurangi per ply (menang cepat = lebih banyak spare plies).
- **Search**: futility (margin 100, depth ≤2), mate-distance, TT di
  quiescence, aspiration ±25 (dua kali percobaan).
- **Draw dimodelkan di search**: 40 ply tanpa tangkapan = draw (0); TT key
  menyertakan hitungan quiet-ply.
- **Langkah terpaksa** (satu-satunya langkah legal) dimainkan langsung.

## Hasil lokal

| Trial | Elo |
|------:|----:|
| 0 | 1.080 |
| 1 | 1.045 |
| 2 | 1.172 |
| 3 | 1.071 |
| 4 | 1.065 |
| 5 | 1.158 |
| 6 | 1.142 |
| **rata-rata** | **1.105** |

Determinisme terverifikasi: trial 0 diulang → Elo 1.080 identik (4-16-4),
state/export identik. Move generation: 20.000 posisi acak cocok dengan
implementasi independen; 107 posisi nyata cocok dengan `legal_moves`.
Waktu berpikir ~78–94 detik/trial lokal (~324 detik bila server 3,86x lebih
lambat — di bawah batas 360 detik).

## Optimization log

- v1 (12.000 node) **~1.030** → 8.000 node **1.105** (+75). Varian 12.000
  node mencapai 1.148 tapi ~470–506 detik di server (>360 detik) — tidak
  dipakai.
- Kemenangan besar: mobilitas eksak +101 Elo; kombinasi search +109 Elo —
  keduanya tidak aditif (plateau).
- Draw-seeking **ditolak**: contempt 1.053, loss-aversion 1.088, gabungan
  1.001 (screening 3 trial) — strategi anti-kalah mendistorsi search.
- Trade-term /48 **ditolak** (screening 1.102 vs baseline 1.127).

## Cara jalan

```
MAKEFUN_ENV_URL=http://127.0.0.1:18080 python3 -P -s main.py
```
