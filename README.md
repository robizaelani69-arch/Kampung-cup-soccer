# Kampung Cup — Make the Best Soccer Game

[![make.fun](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)

Sepak bola kampung 5 lawan 5, dimainkan di browser desktop dengan keyboard dan mouse.
Garuda Kampung (merah) melawan Elang Sawah (biru) dalam pertandingan 2 menit.

## Cara main

- Gerak: WASD / tombol panah
- Oper: Spasi (oper ke rekan setim terbaik ke arah gerakanmu)
- Tembak: tahan J atau klik mouse, lepas untuk menembak (arah tembakan mengikuti mouse)
- Sprint: Shift — memakai stamina, pemain yang kehabisan stamina jadi lambat
- Ganti pemain: Q
- Suara: M (nyala/mati), main lagi setelah full time: R

## Fitur

- Passing, pressing, shooting, dan stamina yang menghargai membangun serangan
- Kiper AI, rekan setim yang membuka ruang, lawan yang menekan dan menembak
- Tembakan melambung, bola memantul di tiang, sorakan penonton saat gol
- Scoreboard dan jam pertandingan, pertandingan bisa berakhir (full time)
- Suara sintetis WebAudio: tendangan, operan, peluit, dan sorakan gol — tanpa file audio

## Menjalankan

```sh
node serve.ts
```

Lalu buka http://localhost:8080 di desktop Chrome.

## Tangkapan layar

Screenshot diambil dari render game ini sendiri di browser, dengan adegan
`?shot=start`, `?shot=play`, `?shot=goal`, dan `?shot=end`.
