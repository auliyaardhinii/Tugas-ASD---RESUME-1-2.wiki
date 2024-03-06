
***
Welcome to the Tugas-ASD---RESUME-1-2 wiki!

**Introduction to Algorithms**

Algoritma bisa di definisikan sebagai sekumpulan instruksi untuk menyelesaikan suatu tugas tertentu. Buku ini akan membahas sejumlah algoritma yang sengaja dipilih karena beberapa alasan. Alasan pertama adalah karena algoritma tersebut cepat. Lalu karena algoritma tersebut juga menyelesaikan problem – problem yang cukup menarik atau kombinasi dari keduanya. Algoritma yang disertakan dalam text book ini dapat dibilang sebagai algoritma yang cukup populer, maka hampir bisa dipastikan implementasi dari algoritma tersebut juga tersedia dalam bahasa pemrograman yang menjadi favorit bagi semuanya. Text book ini sendiri akan lebih mengimplementasi dengan menggunakan bahasa pemrograman python. Implementasi dari suatu algoritma itu bisa terbilang tidak berguna jika tidak memahami tread cover nya. 

* Binary search [1/1]

Disini kita di hadapkan pada studi kasus untuk memecahkan suatu kara dalam suatu dictionary kamus. Kata tersebut diawali dengan huruf K. Kita memulai mencari halaman pertama dari kamus tersebut, dimana dari halaman paling awal hingga menemukan yang kita dari.  Seperti yang kita ketahui, kamus akan menyimpan sekumpulan kata secara terurut dalam alphabet. Dan yang kita ketahui huruf K tidak mungkin berada pada bagian awal kamus. 

* Binary search [2/2]

Kasus pencarian kamus yang sedang kita hadapi bisa dikenal sebagai search problem atau masalah pencarian, dengan salah satu solusi yang dapat kita gunakan yaitu binary search. Binary search merupakan suatu algoritma dimana inputan dari algoritma ini terdiri dari sejumlah elemen yang terurut. Ketika elemen berada dalam list terurut, maka binary search akan mengembalikan posisi dari kata tadi, tetapi jika kata yang dicari tidak ditemukan maka binary search akan mengembalikan nilai nol atau kosong. Sebagai contoh kita akan mecari kata “KRAMEICA INDUSTRIES’ jika pada kata “KRAMERIKA INDUSTRIES” tidak ditemukan, maka algoritma akan mengembalikan posisi dari kata ke ‘AMERIKA INDUSTRI”. Lalu untuk kasus yang kedua dengan kata yang ingin dicari adalah “VANDELAY INDUSTRIES”  dan semisal pada kata tersebut tidak terdapat dalam list dari elemen kita, maka algoritma akan mengembalikan nilai null. 

**A SIMPLER SEARCH (PROBLEM) EXAMPLE**

Disini kita akan dihadapkan pada kasus pencarian yang lebih sederhana, semisal kita memiliki satu angka 1 sampai 100. Dan kita mencoba untuk menebak angka tersebut dengan jumlah tebakan se sedikit mungkin. Untuk setiap tebakan tersebut, kita akan diberi tahu apakah tebakan tadi terlalu kecil, terlalu tinggi, atau tepat. 

- Simple search way 

Semisal saja kita akan menebaknya dengan angka 1,2,3,4... 
Kemudian jika kita menebak dengan angka 1, karena angka nya yang terlalu rendah maka akan terjawab “too low” yang berarti nilai satunya di eliminier. Dan disini kita masih memiliki 99 kemungkinan angka yang lain. Kemudian kita akan menjawa lagi dengan angka 2, dan terjawab kembali “too low” yang berarti kita sydah mengeliminier dua  kemungkinan angka dan masih tersisa 98 kemungkinan angka. Proses ini akan terys berlangsung secara sequential mulai dari angka yang paling kecil hingga angka yang di cari memang ditemukan. Algoritma pencarian semacam ini dikenal dengan istilah simbol search. Disini disebutkan untuk setiap tebakan kalian hanya mengeliminir satu angka saja. Misalkan, kalau angka yang ada dalam pikiran saya adalah 99 maka kalian membutuhkan 99 Kali tebakan bila menggunakan simbol search. 

**A better way to search (binary search)**

di sini kita akan melihat cara yang lebih baik untuk memecahkan permasalahan yang sama yaitu dengan menggunakan A better way to search. Kita dapat memulai dari angka 50 ,dimana angka 50 ini merupakan nilai tengahnya. katakan total jangkauannya mulai dari 1 sampai dengan 100 yang akan kita pilih yang tengahnya yaitu 50. ketika kita menebak 50 dan tebakannya dibilang sebagai too low, maka kita sudah mengeliminir sejumlah 50 angka . pada algoritma ini jauh lebih efisien, bahkan pada tebakan pertama walaupun tebakannya salah kita sudah berhasil mengeliminir setidaknya setengah dari sub search. Kemudian, untuk tebakan kedua kita akan pilih nilai Tengah dari ruas yang sebelah kanan ini gimana tebakan berikutnya adalah 75. dan responnya adalah too high atau terlalu tinggi dan di sini tebakan kita juga dinyatakan salah. Meskipun tebakan kedua kita masih salah tetapi kita sudah berhasil mengeliminir setengah dari reminding numbernya atau setengah dari sisa angkanya. Dengan menggunakan binary search kita selalu menebak angka di posisi Tengah dan kita akan selalu mengeliminir setengah dari jumlah angka yang tersisa Setiap kali kita melakukan tebakan. Angka berikutnya adalah 63 karena 63 ini merupakan nilai Tengah antara 50 dan 75. Pada angka 63 terjadi too high lagi, terus kita coba dengan angka 57. Dan akhirnya ketemu dan ternyata di sini angka yang ada dalam pikiran saya adalah 57. 

**Penjelasan Kinerja Pencarian Biner [1/3]**

Ini adalah pencarian biner. Kita baru saja mempelajari algoritma pertama kita.Inilah berapa banyak angka yang dapat Anda hilangkan setiap saat.

```
100  ITEM  50  25  13  7  4  2  1
```

Hilangkan separuh angka setiap kali dengan pencarian biner. Berapapun angka yang saya pikirkan, kita dapat menebak maksimal tujuh tebakan-karena kita menghilangkan begitu banyak angka pada setiap tebakan. 

Penjelasan Kinerja Pencarian Biner [2/3]


Pencarian sederhana dapat memerlukan 240.000 langkah jika kata yang Anda cari adalah kata terakhir dalam buku.
Dengan setiap langkah pencarian biner, Anda memotong jumlah kata menjadi dua hingga hanya tersisa satu kata.

```
240k  120k  60k  30k  15k  7.5k  3750  1875  438  464  235  118  54  30  15  8  4  2  1
```

**Penjelasan Kinerja Pencarian Biner [3/3]**

Jadi pencarian biner akan memerlukan 18 langkah-perbedaan besar!
Secara umum, untuk daftar n apa pun, penelusuran biner akan memerlukan log2 n langkah untuk dijalankan dalam kasus terburuk, sedangkan penelusuran sederhana akan memerlukan n langkah.

Contoh : 

**Logaritma [1/2]**

Log adalah kebalikan dari eksponensial. 

```
10^2 = 100  log10 100 = 2
10^3 = 1000  log10 1000 = 3
2^3 = 8  log2 8 = 3
2^4 = 16  log2 16 = 4
2^3 = 32  log2 32 = 5
```

Dalam buku ini, ketika saya berbicara tentang waktu berjalan dalam notasi Big O, log selalu berarti log2.

**Logaritma [2/2]**

Saat kita mencari suatu elemen menggunakan pencarian sederhana, dalam kasus terburuk kita mungkin harus melihat setiap elemen. Jadi untuk daftar 8 angka, kita harus memeriksa paling banyak 8 angka.Untuk pencarian biner, kita harus memeriksa elemen log n dalam kasus terburuk.
Untuk daftar 8 elemen, log 8 = 3, karena 2^3 = 8. Jadi untuk daftar 8 angka, Anda harus memeriksa paling banyak 3 angka. Untuk daftar 1.024 elemen, log 1.024 = 10, karena 2^10 == 1.024. Jadi untuk daftar 1.024 angka, Anda harus memeriksa paling banyak 10 angka.

**Pencarian Biner dengan Python [1/2]**

Kita lihat cara menulis pencarian biner dengan Python. Contoh kode di sini menggunakan array. kita dapat menyimpan rangkaian elemen dalam deretan keranjang berurutan yang disebut array. Bucket diberi nomor dimulai dengan 0: bucket pertama berada di posisi #0, bucket kedua #1, bucket ketiga #2, dan seterusnya. Fungsi biner_pencarian mengambil array dan item yang diurutkan. Jika item ada dalam array, fungsi akan mengembalikan posisinya. Kita akan melacak bagian array mana yang harus kita cari.

Pada awalnya, ini adalah keseluruhan array:

```
 Low = 0
 High = len(list) – 1
```

Setiap kali, Anda memeriksa elemen tengah:

```
Mid = (low + high)/2
Guess = list[mid]
```

mid dibulatkan ke bawah oleh Python secara otomatis jika (rendah + tinggi) bukan bilangan genap. Jika perkiraannya terlalu rendah, kita memperbarui nilai rendahnya sesuai dengan itu.

```
If guess < item:
Low = mid +1 
```
Dan jika tebakannya terlalu tinggi, Anda memperbarui yang tinggi.

full code :

```
def binary_search(list,item):
    low = 0
    high = len(list)-1

    while low <= high:
        mid = (low + high)//2
        guess = list[mid]
        if guess == item:
            return mid
        if guess > item:
            high = mid - 1
        else:
            low = mid + 1
    return None

my_list = [1,3,5,7,9]
print(binary_search(my_list,3))
print(binary_search(my_list, -1))
```
#output
1
None






