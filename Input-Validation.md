## Memeriksa apakah data yang akan di input user sudah tersedia pada database.

### Magic Parameter
Apabila kita mengeksekusi parameter url seperti berikut secara manual, maka kita akan mendapatkan nilai "1" apabila data sudah tersedia pada database.
```
?magic[database][data]=exist&from=basisdata&where[basisdata_nama]=opensource_cms
```
### Magic Attribut
Magic parameter tidak perlu dieksekusi secara manual, apabila anda ingin menampilkan laporan error pada kontrol input hanya perlu menambahkan attribute: `error-if-db-data-exist="?magic[database][data]=exist&from={{nama_table}}"`
```html
<input type="text" name="basisdata_nama" error-if-db-data-exist="?magic[database][data]=exist&from=basisdata" />
```
Hanya dengan menambahkan attribute tersebut, maka apabila value yang di inputkan sudah terdapat pada database, maka kontrol input akan berwarna merah, dalam hal ini anda tidak perlu menulis kode PHP maupun kode Javascript-nya tapi cukup berurusan dengan code html.