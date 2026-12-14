# Laporan Praktikum 09 - Konstruksi Binary Tree & Algoritma Traversal (DFS & BFS)

## Identitas Mahasiswa
* **Nama**  : Bimasakti Dava Kevinnatha
* **NIM**   : 250403010030
* **Mata Kuliah** : INF105 Struktur Data

---

## Hasil Eksekusi Program & Unit Test

### 1. Eksekusi `praktikum_09.py`
![Hasil Praktikum 09](pertemuan-09/IMG_8156.jpeg)

### 2. Eksekusi `test_praktikum_09.py` (`unittest`)
![Hasil Unit Test](pertemuan-09/IMG_8157.jpeg)

---

## Jawaban Pertanyaan Analisis

### 1. Kategori Binary Tree pada Tugas 1
Pohon tersebut termasuk ke dalam kategori **General Binary Tree** (atau **Incomplete Binary Tree** biasa) dan **tidak** memenuhi kriteria dari keempat jenis pohon khusus tersebut:
* **Bukan Full Binary Tree:** Simpul `C` hanya memiliki 1 anak (anak kanan `F`) dan tidak memiliki anak kiri. Syarat *Full Binary Tree* adalah setiap simpul harus memiliki tepat 0 atau 2 anak.
* **Bukan Complete Binary Tree:** Pengisian simpul pada level terakhir (level 2) tidak dilakukan secara rapat dari kiri ke kanan—simpul `F` berada di posisi anak kanan dari `C`, sedangkan posisi anak kiri dari `C` kosong.
* **Bukan Perfect Binary Tree:** Tidak semua simpul internal memiliki 2 anak dan total simpulnya hanya 6 (seharusnya $2^{h+1} - 1 = 2^3 - 1 = 7$ simpul untuk pohon setinggi $h=2$).
* **Bukan Skewed Binary Tree:** Cabang simpul menyebar ke sisi kiri dan kanan, tidak miring ke satu arah saja.

### 2. Mengapa Kalkulasi Ukuran & Penghapusan Direktori Menggunakan Post-Order (LRN)?
Sistem operasi wajib menggunakan pola **Post-Order Traversal (Left -> Right -> Node)** karena adanya ketergantungan (*dependency*) dari bawah ke atas (*bottom-up*):
* **Kalkulasi Ukuran Direktori:** Sebuah folder induk tidak memiliki ukuran mandiri selain akumulasi dari seluruh berkas dan subfolder di dalamnya. Sistem harus mengunjungi dan menjumlahkan seluruh *subtree* anak terlebih dahulu sebelum menghitung totalnya di simpul induk (*Node*).
* **Penghapusan Direktori:** Sistem file tidak bisa menghapus folder induk selama masih ada berkas atau subfolder aktif di dalamnya (*directory not empty*). Dengan Post-Order, seluruh isi terdalam (*leaf*) dihapus lebih dulu, baru kemudian folder induknya dihapus agar tidak meninggalkan *orphan nodes* (simpul yatim tanpa referensi induk). Jika menggunakan Pre-Order, induk diproses sebelum isi anaknya selesai ditelusuri.

### 3. Rekonstruksi Unik Hanya dari Pre-Order dan Post-Order
**Tidak dapat direkonstruksi secara unik** (kecuali jika diketahui pohon tersebut adalah *Full Binary Tree*). Tanpa urutan **In-Order**, kita hanya bisa menentukan simpul *root*, tetapi tidak bisa membedakan apakah satu-satunya anak dari sebuah simpul berada di posisi **anak kiri** atau **anak kanan**.

**Contoh dua pohon berbeda yang memiliki urutan Pre-Order dan Post-Order yang sama:**

* **Pohon 1 (Condong Kiri):** `A` sebagai root, `B` sebagai **anak kiri** dari `A`.
  ```text
    A
   /
  B
