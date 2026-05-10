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
