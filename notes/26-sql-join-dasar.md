# SQL JOIN dasar

Kategori: Web

## Ringkasan

JOIN menggabungkan baris dari dua tabel berdasarkan kolom yang berhubungan, misalnya registrasi dengan peserta lewat peserta_id. INNER JOIN hanya menampilkan yang cocok di kedua sisi.

## Contoh

SELECT p.nama, r.slot FROM registrasi r JOIN peserta p ON p.id = r.peserta_id;

## Latihan

Tulis kueri daftar peserta beserta nama turnamennya.
