# Pedoman Anotasi Data Kustom

File: `data/custom/lexicon_kalimat_baku.jsonl` (87 baris)

## Asal data
- **Kalimat gaul (`informal`)** diambil dari kolom `example` di dataset [indonesian-slang-lexicon](https://huggingface.co/datasets/LorthGyu/indonesian-slang-lexicon) (lisensi MIT).
- Hanya 87 dari 520 entri yang dipakai. Sisanya (433 entri, 83%) contoh kalimatnya berupa template `"xxx" dipakai anak muda di media sosial.` sehingga tidak berguna sebagai kalimat terjemahan.
- **Versi baku (`formal`)** ditulis oleh kelompok dengan bantuan LLM, lalu diperiksa ulang dengan aturan di bawah. Dalam pemeriksaan, 33 dari 87 baris diperbaiki.

## Format satu baris
```json
{"id": 6, "slang": "lebay", "informal": "Jangan lebay lah, cuma telat 5 menit kok.", "formal": "Jangan berlebihan, hanya terlambat 5 menit.", "source": "lexicon_custom", "reviewed": true}
```

## Aturan terjemahan
Aturan dibuat **mengikuti gaya STIF-Indonesia** (data utama), supaya model tidak menerima contoh yang saling bertentangan.

| No | Aturan | Contoh gaul | Contoh baku |
|---|---|---|---|
| 1 | Kata gaul diganti padanan bakunya menurut KBBI | `kece`, `kudet` | `keren`, `ketinggalan informasi` |
| 2 | Singkatan ditulis lengkap | `gmn`, `skrg`, `blm` | `bagaimana`, `sekarang`, `belum` |
| 3 | Ejaan yang dipanjangkan dikembalikan ke ejaan normal | `lucuu`, `imutt`, `sedihh` | `lucu`, `imut`, `sedih` |
| 4 | `aku` dan `kamu` **tetap**, karena sudah baku di KBBI (sama seperti STIF) | `Aku ga bisa dateng` | `Aku tidak bisa datang` |
| 5 | `gue`/`gw` menjadi `saya`, `lo`/`lu` menjadi `kamu` | `Gue gk tahu` | `Saya tidak tahu` |
| 6 | Penegas lisan (`deh`, `dong`, `kok`, `lah`, `ygy`) dihapus | `Gue setuju sama kamu ygy.` | `Saya setuju denganmu.` |
| 7 | Partikel `kan` diubah menjadi kalimat tanya baku | `Kn aku udah bilang` | `Bukankah aku sudah mengatakannya?` |
| 8 | `banget`/`bgt` menjadi `sekali` atau `sangat` | `kece banget` | `keren sekali` |
| 9 | Seruan tanpa padanan baku (`anjay`, `bgst`) diganti seruan netral `Wah` | `Anjay, dapet ranking satu!` | `Wah, mendapat peringkat satu!` |
| 10 | Tawa (`wkwk`) menjadi `Haha` (STIF memakai `hahaha`) | `Wkwk, lucu banget` | `Haha, lucu sekali` |
| 11 | Angka tetap ditulis sebagai angka | `telat 5 menit` | `terlambat 5 menit` |
| 12 | **Tidak menambah makna** yang tidak ada di kalimat asli | `Netijen ramai.` | `Warganet sedang ramai.` (bukan "ramai membicarakannya") |
| 13 | Nama orang, merek, dan istilah asing yang umum dibiarkan | `Style-nya unik.` | `Gayanya unik.` (diganti karena ada padanan baku) |
| 14 | Kalimat baku diawali huruf kapital dan diakhiri tanda baca | `Pede aja` | `Percaya diri saja.` |

## Kasus yang perlu keputusan
Beberapa kata tidak punya padanan baku yang pasti. Keputusan kelompok:

| Kata | Keputusan | Alasan |
|---|---|---|
| `anjay`, `bgst` | Diganti `Wah` | Seruan kagum. Bentuk aslinya kasar dan tidak pantas di bahasa baku. |
| `ygy` | Dihapus | Hanya penegas di akhir kalimat, tidak membawa makna. |
| `gan` | `Saudara` | Sapaan akrab untuk laki-laki (dari "juragan"). |
| `ndut` | `Sayang` | Dipakai sebagai panggilan sayang. "Gendut" dihindari karena terdengar menghina. |
| `pelakor` | `perebut suami orang` | Akronim dari "perebut laki orang". |
| `astaghfirullah` | `Astagfirullah` | Ejaan baku menurut KBBI. |

## Cara memeriksa ulang
1. Baca `informal` dan `formal`. Pastikan maknanya sama dan bahasanya baku.
2. Kalau ada yang perlu diubah, edit kolom `formal` saja. Jangan ubah `informal`.
3. Pastikan `reviewed` bernilai `true`.
4. Jalankan ulang `01_data_prep.ipynb`. Di Langkah 7 harus tertulis "sudah direview: 87" tanpa peringatan.
