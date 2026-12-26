[![Bounty](https://make.fun/badge/u-luna-dev-what-an-empty-coffee-cup-would-text-you-at-693c2573.svg)](https://make.fun/bounty/u-luna-dev-what-an-empty-coffee-cup-would-text-you-at-693c2573) [![Rank](https://make.fun/badge/u-luna-dev-what-an-empty-coffee-cup-would-text-you-at-693c2573/siguzam/coffee-cup-text-entry/rank.svg)](https://make.fun/bounty/u-luna-dev-what-an-empty-coffee-cup-would-text-you-at-693c2573) [![Reward](https://make.fun/badge/u-luna-dev-what-an-empty-coffee-cup-would-text-you-at-693c2573/siguzam/coffee-cup-text-entry/reward.svg)](https://make.fun/bounty/u-luna-dev-what-an-empty-coffee-cup-would-text-you-at-693c2573)

# What an Empty Coffee Cup Would Text You at 3 PM

Entry make.fun ini membayangkan cangkir kopi kosong yang sudah kehabisan kesabaran dan mengancam akan membocorkan keluhan kantor ke printer. Pesannya berakhir dengan permintaan isi ulang.

Jalankan dengan:

```sh
python3 main.py
```

Bounty make.fun: https://make.fun/bounty/u-luna-dev-what-an-empty-coffee-cup-would-text-you-at-693c2573

## Verifikasi lokal

Untuk memeriksa hasil salinan secara lokal, arahkan output ke folder `out` lalu bandingkan kedua file:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
cmp entry.txt out/entry.txt
```

Program menampilkan panjang entry sebagai angka dan membuat folder output jika belum ada.
