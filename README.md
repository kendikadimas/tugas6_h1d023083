# H1D023083_Tugas6

## Proses Passing Data

1. Pengguna mengisi **Nama**, **NIM**, dan **Tahun Lahir** di halaman form (`form_data.dart`).

2. Saat tombol **Kirim Data** ditekan, data dari `TextEditingController` dikirim ke halaman tampilan (`tampil_data.dart`) menggunakan `Navigator.push()`.

   ```dart
   Navigator.push(
     context,
     MaterialPageRoute(
       builder: (context) => TampilDataPage(
         nama: namaController.text,
         nim: nimController.text,
         tahun: tahunController.text,
       ),
     ),
   );
   ```
3. Di halaman tampil_data.dart, data diterima melalui konstruktor dan disimpan dalam variabel:

```dart
final String nama;
final String nim;
final String tahun;

const TampilDataPage({
  required this.nama,
  required this.nim,
  required this.tahun,
});
```
4. Data tersebut kemudian ditampilkan di layar menggunakan widget Text():

```dart
Text("Nama: $nama");
Text("NIM: $nim");
Text("Tahun Lahir: $tahun");
```
### Alur Singkat
```
Form Input → Navigator.push() → Halaman Tampil Data
```
Dengan cara ini, data dari form berhasil diteruskan ke halaman lain dan ditampilkan ke pengguna.
