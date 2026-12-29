# Modul 8: Enkapsulasi dan Access Modifier

Proyek ini berisi contoh dan latihan Python tentang **enkapsulasi**. Enkapsulasi adalah cara mengatur data di dalam sebuah class agar penggunaannya lebih terkontrol.

Materi di sini cocok untuk pemula yang sudah mengenal dasar-dasar Python, seperti variabel, fungsi, dan class.

## Materi dalam folder ini

| File | Isi |
| --- | --- |
| `KonsepEnkapsulasi.py` | Contoh atribut publik dan protected pada class `Mahasiswa`. |
| `AccessModifiers.py` | Contoh atribut publik, protected, dan private. |
| `SingleDoubleUnderscore.py` | Perbedaan awalan satu garis bawah (`_`) dan dua garis bawah (`__`). |
| `PropertyDecorators.py` | Penggunaan `@property` dan setter untuk membaca serta memvalidasi nilai. |
| `LatihanAccessModifiers.py` | Latihan enkapsulasi melalui contoh rekening bank. |
| `StudiKasusEnkapsulasi.py` | Studi kasus class mahasiswa dan pewarisan class. |
| `TugasAccessModifiers.py` | Latihan penggunaan atribut private dan validasi nilai. |

## Persiapan

1. Pasang Python 3 di komputer.
2. Buka terminal atau PowerShell.
3. Pastikan Python dapat dijalankan dengan perintah:

   ```bash
   python --version
   ```

Tidak ada paket tambahan yang perlu dipasang.

## Cara menjalankan

Jalankan terminal dari folder proyek, lalu pilih salah satu file. Contohnya:

```bash
python KonsepEnkapsulasi.py
```

Ganti nama file sesuai contoh yang ingin dicoba, misalnya:

```bash
python PropertyDecorators.py
```

Beberapa file latihan akan meminta masukan melalui terminal. Jalankan satu file setiap kali agar hasilnya mudah dipahami.

## Catatan singkat

- Atribut tanpa garis bawah, seperti `nama`, adalah atribut publik dan dapat diakses langsung.
- Awalan satu garis bawah, seperti `_nilai`, menandakan bahwa atribut sebaiknya dianggap sebagai bagian internal class. Python tetap mengizinkan akses langsung; ini adalah konvensi.
- Awalan dua garis bawah, seperti `__jurusan`, mengaktifkan *name mangling*. Ini membantu menghindari akses atau perubahan yang tidak disengaja, tetapi bukan perlindungan keamanan mutlak.
- `@property` memungkinkan atribut dibaca atau diubah melalui method, termasuk dengan menambahkan validasi.

## Tujuan belajar

Setelah mencoba contoh-contoh di folder ini, diharapkan pemula dapat memahami cara membatasi akses ke data class, menggunakan property, dan memvalidasi perubahan nilai.
