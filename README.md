# 📘 Modul 2: HTML (Table, Form, Frame, Hyperlink)

## 🎯 Tujuan Pembelajaran
Setelah mempelajari modul ini, mahasiswa mampu:
1. Membuat tabel menggunakan elemen HTML dengan berbagai atribut.
2. Merancang form untuk input data pengguna.
3. Memahami penggunaan frame/iframe dalam menampilkan halaman lain.
4. Membuat hyperlink untuk navigasi antarhalaman atau menuju sumber eksternal.

---

## 1. 📑 Table (Tabel)
Tabel digunakan untuk menyajikan data dalam bentuk baris dan kolom.

### Struktur Dasar:
```html
<table border="1">
  <tr>
    <th>Nama</th>
    <th>Umur</th>
    <th>Kota</th>
  </tr>
  <tr>
    <td>Ani</td>
    <td>21</td>
    <td>Makassar</td>
  </tr>
  <tr>
    <td>Budi</td>
    <td>22</td>
    <td>Jakarta</td>
  </tr>
</table>
```

---

## 2. 📝 Form (Formulir)
Form digunakan untuk mengumpulkan input dari pengguna.

### Struktur Dasar:
```html
<form action="proses.php" method="post">
  <label>Nama:</label>
  <input type="text" name="nama"><br><br>
  
  <label>Email:</label>
  <input type="email" name="email"><br><br>
  
  <label>Password:</label>
  <input type="password" name="password"><br><br>
  
  <label>Jenis Kelamin:</label>
  <input type="radio" name="gender" value="Pria">Pria
  <input type="radio" name="gender" value="Wanita">Wanita<br><br>
  
  <label>Hobi:</label>
  <input type="checkbox" name="hobi" value="Membaca">Membaca
  <input type="checkbox" name="hobi" value="Olahraga">Olahraga<br><br>
  
  <input type="submit" value="Kirim">
</form>
```

---

## 3. 🖼️ Frame & Iframe
Iframe digunakan untuk menampilkan halaman lain di dalam halaman web.

### Contoh penggunaan iframe:
```html
<iframe src="https://www.unm.ac.id" width="600" height="400"></iframe>
```

---

## 4. 🔗 Hyperlink
Hyperlink memungkinkan pengguna berpindah ke halaman lain atau membuka sumber eksternal.

### Contoh:
```html
<a href="halaman2.html">Ke Halaman 2</a>
<a href="https://www.google.com" target="_blank">Buka Google</a>
```

---

# 🧩 Tugas dan Latihan Eksplorasi

## 1. 📑 Table
- Buat tabel data sesuai tema pilihanmu (jadwal kuliah, menu makanan, data film, data game, dsb).  
- Minimal 5 baris dan 4 kolom.  
- Gunakan **colspan** atau **rowspan** - **(Opsional)**
- Tambahkan `<caption>` - **(Opsional)** 
- 👉 Tema berbeda untuk setiap mahasiswa.

## 2. 📝 Form
- Tema bebas (form seminar, belanja online, booking hotel, dsb).  
- Harus ada minimal: `text`, `email`, `password`, `radio`, `checkbox`, `select`/`dropdown`, dan submit.  
- Gunakan **placeholder** dan **required** minimal di 2 input - **(Opsional)**.
- 👉 Tema berbeda untuk setiap mahasiswa.

## 3. 🖼️ Frame / Iframe
- Tampilkan minimal 2 halaman berbeda dengan iframe.  
- Ukuran iframe berbeda-beda.  
- Tambahkan teks penjelasan di atas iframe.  
- 👉 Halaman/website berbeda tiap mahasiswa.

## 4. 🔗 Hyperlink *(Opsional)*
- Buat minimal 3 halaman HTML (Home, Profil, Kontak).  
- Hubungkan dengan **menu hyperlink** di setiap halaman.  
- Tambahkan minimal 1 link eksternal dengan `target="_blank"`   
- 👉 Tema halaman berbeda tiap mahasiswa.

## 5. 🎯 Tugas Akhir Modul *(Opsional)*
Gabungkan semua hasil ke dalam satu **mini website sederhana**:
- Minimal ada `index.html` + halaman tambahan.  
- Tema bebas (setiap mahasiswa harus berbeda).  
- Kreativitas dinilai lebih tinggi daripada keseragaman.

---

## 📚 Referensi
- [W3Schools HTML Tutorial](https://www.w3schools.com/html/)  
- [MDN Web Docs - HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
