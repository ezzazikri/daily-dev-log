# Menguji API dari status code

Kategori: QA

## Ringkasan

Status code memberi petunjuk pertama: 200 berhasil, 201 dibuat, 400 permintaan salah, 401 belum login, 403 dilarang, 404 tidak ditemukan, 500 kesalahan server. Selalu cek juga isi responsnya, bukan code saja.

## Contoh

Login kata sandi salah seharusnya 401 dengan pesan jelas, bukan 500.

## Latihan

Petakan lima skenario API login ke status code yang diharapkan.
