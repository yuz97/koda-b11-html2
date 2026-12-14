# Membuat Papan Catur

papan catur dibuat dengan tag table yang terdiri dari :

- table : bagian pembungkus paling luar
- thead : berada didalam pembungkus table
- tr : _table-row_ mengatur baris pada table berada dialam thead
- th : _table-head_ berada didalam tr
- tbody : berada didalam pembungkus table sejajar dengan _thead_
- tr :_table-row_ mengatur baris pada table berada dialam tbody
- td : _table-data_ berada didalam tr yg dibungkus _tbody_
- isian data mengunakan `&nbsp;` utk membuat space karena jika diisi `" "` akan mencetak tanda petik 2 dan tag th / tag td tidak boleh kosong

  ![papan_catur](papan_catur.png)
