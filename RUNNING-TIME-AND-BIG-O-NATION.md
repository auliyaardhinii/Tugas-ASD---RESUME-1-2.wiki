**RUNNING TIME AND BIG O NATION**

pertama-tama kita akan memahami yang namanya running time. Secara umum kita selalu dihadapkan pada kebutuhan untuk memilih algoritma yang paling efisien dimana kita selalu berusaha untuk melakukan optimasi baik dalam hal waktu maupun ukuran waktu. Pada bagian pertama akan kita sudah mempelajari binary search dan juga simple search. Pertanyaan disini adalah berapa banyak waktu yang bisa kita optimum kan dengan menerapkan lain dari binary search. Pendekatan pertama adalah memeriksa setiap nomor, satu per satu. Jika ini adalah daftar 100 angka, dibutuhkan hingga 100 tebakan. Kalau daftar 4 miliar angka, dibutuhkan hingga 4 miliar tebakan. Jadi jumlah tebakan maksimal sama dengan besarnya daftar. Ini disebut waktu linier. Pencarian biner berbeda Jika daftarnya terdiri dari 100 item, paling banyak dibutuhkan 7 tebakan. Jika daftarnya berisi 4 miliar item, paling banyak dibutuhkan 32 tebakan. Pencarian biner berjalan dalam waktu logaritmik (atau waktu log, sebagaimana penduduk asli menyebutnya). 

**BIG O NOTATION**

Big O notation adalah notasi khusus yang memberitahukan seberapa cepat suatu algoritma. Di sini Mungkin kalian berpendapat bahwa ngapain sih kita harus memperhatikan bikin notation kenapa kita tidak langsung pakai saja algoritmanya nah ternyata dalam kehidupan sehari-hari mostly Kita akan menggunakan algoritma yang didorong oleh orang lain. oleh karenanya ada baiknya bagi kita untuk bisa mengidentifikasi atau membandingkan antara algoritma yang satu dengan algoritma lainnya. Di bagian ini, saya akan menjelaskan apa itu notasi Big O dan memberi Anda daftar waktu berjalan paling umum untuk algoritma yang menggunakannya.

Contoh : 
Di sini kita dihadapkan pada suatu contoh kasus book is writing essays algorithm for NASA. 
dalam kasus ini ada seseorang yang namanya Bob Bop ini diminta untuk menuliskan suatu algoritma yang akan digunakan oleh Nasa algoritma ini akan dijalankan sewaktu melakukan pendataan roket di bulan dimana algoritma ini digunakan untuk membantu proses perhitungan terkait lokasi pendaratan dan untuk kasus ini pop hanya memiliki waktu 10 detik saja. Bob sedang mencoba untuk memutuskan antara pencarian sederhana dan pencarian biner. Algoritmanya harus cepat dan benar. Bob menuliskan algoritma Sin persatu ini maka sangat kecil kemungkinan untuk membuat suatu kesalahan. Di sisi lain, pencarian sederhana lebih mudah untuk ditulis, dan kecil kemungkinan terjadinya bug. Dan Bob benar-benar tidak ingin bug dalam kode mendaratkan roket!

**ALGORITHM RUNNING TIMES GROW AT DIFFERENT RATES**

- Anggap saja diperlukan 1 milidetik untuk memeriksa satu elemen.

- Untuk ekstra hati-hati, Bob memutuskan untuk mengatur waktu kedua algoritma dengan daftar 100 elemen.

- Dengan pencarian sederhana, Bob harus memeriksa 100 elemen, sehingga pencarian membutuhkan waktu 100 ms untuk dijalankan.

- Di sisi lain, dia hanya perlu memeriksa 7 elemen dengan pencarian biner (log2 100 kira-kira 7), sehingga pencarian tersebut membutuhkan waktu 7 ms untuk dijalankan.

Namun secara realistis, daftar tersebut akan memiliki lebih dari satu miliar elemen. Bob menjalankan penelusuran biner dengan 1 miliar elemen, dan memerlukan waktu 30 ms (log2 1.000.000.000 kira-kira 30). "Pencarian biner sekitar 15 kali lebih cepat daripada pencarian sederhana, karena pencarian sederhana memerlukan waktu 100 ms dengan 100 elemen, dan pencarian biner memerlukan waktu 7 ms. Jadi pencarian sederhana akan memakan waktu 30 x 15 = 450 ms, bukan? Jauh di bawah ambang batas saya yaitu 10 detik." Bob memutuskan untuk melakukan pencarian sederhana. Ternyata Bob salah, durasi pencarian sederhana dengan 1 miliar item adalah 1 miliar ms, yaitu 11 hari. Masalahnya adalah waktu berjalan untuk pencarian biner dan pencarian sederhana tidak tumbuh pada tingkat yang sama. 

```
                       | SIMPLE SEARCH    |   BINARY SEARCH 
--------------------------------------------------------------
100 elements           |   100ms          |     7ms
10.000 elements        |  10 seconds      |     14ms 
1.000.000.000 elements |  11 days         |     32ms
---------------------------------------------------------------
```
Seiring bertambahnya jumlah item, pencarian biner membutuhkan lebih banyak waktu untuk dijalankan. Namun pencarian sederhana membutuhkan lebih banyak waktu untuk dijalankan. Jadi ketika daftar angka semakin besar, pencarian biner tiba-tiba menjadi jauh lebih cepat dibandingkan pencarian sederhana. Oleh karena itu, mengetahui berapa lama waktu yang dibutuhkan suatu algoritme untuk berjalan saja tidak cukup—Anda perlu mengetahui berapa lama waktu yang berjalan meningkat seiring bertambahnya ukuran daftar, di situlah notasi Big O berperan.

**BIG O NOTATION EXPLAINED**

Notasi Big O memberi tahu Anda seberapa cepat suatu algoritma. Misalnya, Anda memiliki daftar ukuran n. Pencarian sederhana perlu memeriksa setiap elemen, sehingga memerlukan n operasi. Run time dalam notasi Big O adalah O(n). Big O tidak memberi tahu Anda kecepatan dalam hitungan detik. Notasi O Besar memungkinkan Anda membandingkan jumlah operasi. Ini memberi tahu Anda seberapa cepat algoritme berkembang. Ini memberi tahu Anda jumlah operasi yang akan dilakukan suatu algoritma. Disebut notasi O Besar karena Anda membutuhkan "O besar" di depan jumlah operasi.

**Visualizing different Big O run times (another simple case study)**

Berikut contoh praktis yang bisa Anda ikuti di rumah dengan beberapa lembar kertas dan pensil. Misalkan Anda harus menggambar kotak yang terdiri dari 16 kotak.

```
----------------
1 | 2  | 3 | 4 |
5 | 6  | 7 | 8 |
9 | 10 | 1 | 12|
13| 14 | 15| 16|
----------------
```

- cara yang paling sederhana tentunya adalah menggambar 16 posisiny satu persatu
- notasi Big O menghitung jumlah operasi
- Dalam contoh ini, menggambar satu kotak adalah satu operasi, Anda harus menggambar 16 kotak. Berapa banyak operasi yang diperlukan untuk menggambar satu kotak dalam satu waktu.

**Algorithm 1**

- Setiap lipatan menggandakan jumlah kotak. Anda membuat 16 kotak dengan 4 operasi!
- Kita dapat "menggambar" kotak dua kali lebih banyak pada setiap lipatan, sehingga Anda dapat menggambar 16 kotak dalam 4 langkah.
- Berapa waktu berjalan untuk algoritma ini? 1 membutuhkan waktu O(n), dan algoritma 2 membutuhkan waktu O(log n).

**BIG O ESTABLISHES A WORST CASE RUNTIME**

Misalkan Anda menggunakan pencarian sederhana untuk mencari seseorang di buku telepon. kita tahu bahwa pencarian sederhana membutuhkan waktu O(n) untuk dijalankan, yang berarti dalam kasus terburuk, Anda harus memeriksa setiap entri di buku telepon kita. Dalam hal ini, Anda sedang mencari Adit. Orang ini adalah entri pertama dalam buku telepon Anda. Jadi Anda tidak perlu melihat setiap entri—Anda menemukannya pada percobaan pertama. Apakah algoritma ini memakan waktu O(n)? Atau apakah butuh waktu O(1) karena Anda menemukan orang tersebut pada percobaan pertama.

**SOME COMMON BIG O RUNTIME**

Berikut waktu pengoperasian Big O yang sering Anda temui, diurutkan dari yang tercepat hingga yang paling lambat:

- O(log n), juga dikenal sebagai waktu log. Contoh: Binary Search.

- O(n), juga dikenal sebagai waktu linier. Contoh: Simple Search.

- O(n * log n). Contoh: Algoritme pengurutan cepat, seperti quicksort (akan dibahas di bab 4).

- O(n²). Contoh: Algoritme pengurutan yang lambat, seperti pengurutan pilihan.

- O(n!). Contoh: Algoritme yang sangat lambat, seperti staf penjualan keliling. 

- Misalkan kita menggambar kotak yang terdiri dari 16 kotak lagi, dan Anda dapat memilih dari 5 algoritma berbeda untuk melakukannya.

- kita dapat melakukan 10 operasi per detik.

- Jika kita menggunakan algoritma pertama, kita memerlukan waktu O(log n) untuk menggambar grid.

- Dengan waktu O(log n), kita memerlukan 4 operasi untuk menggambar kotak yang terdiri dari 16 kotak (log 16 adalah 4). Jadi, kita memerlukan waktu 0,4 detik untuk menggambar kisi-kisinya.

- Bagaimana jika Anda harus menggambar 1.024 kotak? kita memerlukan log 1.024 = 10 operasi, atau 1 detik untuk menggambar kotak yang terdiri dari 1.024 kotak.

- Angka-angka ini menggunakan algoritma pertama.

- Algoritma kedua lebih lambat, memerlukan waktu O(n)

- Diperlukan 16 operasi untuk menggambar 16 kotak, dan diperlukan 1.024 operasi untuk menggambar 1.024 kotak. 

**BIG O NOTATION (RECAP)**

Untuk saat ini, kesimpulan utamanya adalah sebagai berikut:

- Kecepatan algoritma tidak diukur dalam hitungan detik, namun dalam pertumbuhan jumlah operasi.

- Sebaliknya, kita berbicara tentang seberapa cepat waktu berjalan suatu algoritma meningkat seiring dengan meningkatnya ukuran input.

- Waktu berjalannya algoritma dinyatakan dalam notasi Big O.

- O(log n) lebih cepat dari O(n), tetapi menjadi jauh lebih cepat seiring bertambahnya daftar item yang Anda cari.
