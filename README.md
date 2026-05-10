# UTS Teknik Kompilasi

**Nama :** Muhammad Rifqi Alfaris

**NIM :** 231011403428

**Kelas :** 06TPLE003

**Mata Kuliah :** Teknik Kompilasi

---

## Perubahan yang Dilakukan

###  TUGAS 1 — Update Regex Lexer

Pada fungsi `__init__`, program menggunakan Regular Expression (Regex) untuk memecah teks kode menjadi token (potongan kecil seperti angka, variabel, atau simbol). Kita perlu menambahkan `\^` ke dalam kelompok simbol matematika.

```python
# Sebelum
self._tokens = iter(re.findall(r'[a-zA-Z_]\w*|\d+(?:\.\d+)?|[+*/()\-]', source) + ['?'])

# Sesudah
self._tokens = iter(re.findall(r'[a-zA-Z_]\w*|\d+(?:\.\d+)?|[+*/()\-\^]', source) + ['?'])
```
> Saya menggunakan \^ karena tanda caret memiliki arti khusus dalam regex, sehingga perlu di-escape agar dibaca sebagai karakter biasa.

---

###  TUGAS 2 — Implementasi Fungsi power()
Saya menggunakan pola perulangan while yang sama dengan fungsi `term()`. Karena pangkat berada di atas perkalian/pembagian dalam hierarki, fungsi `power()` akan memanggil `self.factor()` (yang menangani angka dasar atau variabel).
```python
def power(self):
    node = self.factor()
    while self._current == '^':
        op = self._current
        self.advance()
        node = BinOp(left=node, op=op, right=self.factor())
    return node
  ```  
---

###  TUGAS 3 — Hubungkan Hierarki di term()
Agar perpangkatan dihitung lebih dulu dari perkalian/pembagian (Operator Precedence), fungsi `term()` tidak boleh lagi langsung memanggil `self.factor()`. Fungsi `term()` harus memanggil `self.power()` terlebih dahulu.
```python
# Sebelum
def term(self):
    node = self.factor()
    while self._current in ('*', '/'):
        op = self._current
        self.advance()
        node = BinOp(left=node, op=op, right=self.factor())
    return node

# Sesudah
def term(self):
    node = self.power()
    while self._current in ('*', '/'):
        op = self._current
        self.advance()
        node = BinOp(left=node, op=op, right=self.power())
    return node
```
## Hasil Uji Coba (Jika Dijalankan)
> Setelah ketiga tugas di atas digabungkan, kode uji coba di sel ke-3 akan menghasilkan Three Address Code (TAC) yang benar seperti ini:
```
Input: a ^ 2 + b * c

--- Output Three Address Code (TAC) ---
t1 = a ^ 2
t2 = b * c
t3 = t1 + t2
```
---

### Jawaban untuk Pertanyaan Refleksi
1. Mengapa fungsi `power()` harus dipanggil di dalam `term()`, bukan sebaliknya? Jelaskan kaitannya dengan Operator Precedence.

Jawab:

Dalam metode Recursive Descent Parsing, urutan pemanggilan fungsi menentukan hierarki atau Operator Precedence. Fungsi yang dipanggil lebih awal (seperti expr lalu term) menangani operator dengan prioritas rendah, sedangkan fungsi yang dipanggil paling dalam menangani prioritas tertinggi. Karena `term()` (perkalian/pembagian) memanggil `power()` (pangkat), operasi pangkat akan dievaluasi dan dibuatkan node-nya lebih dulu di dasar cabang pohon (Abstract Syntax Tree). Jika dibalik, perkalian akan dikerjakan lebih dulu dari pangkat, yang mana menyalahi aturan matematika standar.

2. Apa yang terjadi pada fase Analisis Semantik jika variabel z digunakan dalam kode sumber tetapi tidak ada di symbol_table?

Jawab:

Akan terjadi Semantic Error. Pada mini-compiler ini, saat fungsi `factor()` membaca sebuah variabel berupa huruf (seperti z), ia akan mengecek apakah z terdaftar di dalam `self._env` (yang merepresentasikan symbol_table). Jika tidak ada, program akan langsung melemparkan exception berupa ParserError("Semantic Error: Undefined variable 'z'") dan proses kompilasi akan terhenti.

3. Jelaskan mengapa dalam TAC, instruksi untuk `a ^ 2` harus muncul sebelum instruksi untuk `+`.

Jawab:

Three Address Code (TAC) dihasilkan dengan menelusuri Abstract Syntax Tree (AST) menggunakan metode bottom-up (dari daun terbawah naik ke akar pohon). Karena operator pangkat (`^`) memiliki prioritas lebih tinggi daripada tambah (`+`), node pangkat berada di posisi lebih bawah pada pohon. TAC harus menyelesaikan perhitungan `a ^ 2` terlebih dahulu untuk menyimpannya ke dalam variabel sementara (misalnya `t1`), sehingga nilai t1 tersebut bisa digunakan oleh instruksi penjumlahan (`+`) yang ada di tingkat atasnya.

