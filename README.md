1. Konversi RGB ke Grayscale  
Gambar berwarna terdiri dari tiga komponen utama: merah (R), hijau (G), dan biru (B). Setiap pixel punya tiga nilai tersebut dengan rentang 0–255. Saat dikonversi ke grayscale, ketiga nilai itu digabung menjadi satu angka intensitas abu-abu. Cara paling sederhana adalah mengambil rata-rata dari R, G, dan B, sehingga setiap pixel hanya punya satu nilai keabuan. Hasilnya, gambar berubah dari berwarna menjadi abu-abu dengan tingkat terang-gelap yang sama seperti gambar asli.

2. Konversi Grayscale ke Biner  
Gambar grayscale memiliki nilai intensitas pixel dari 0 sampai 255, yang menunjukkan tingkat terang atau gelap. Jika dikonversi ke biner, gambar hanya akan memiliki dua warna: hitam dan putih. Prosesnya dilakukan dengan menentukan ambang batas (threshold), misalnya 128. Pixel dengan nilai lebih besar atau sama dengan 128 akan diubah menjadi putih (255), sedangkan pixel dengan nilai lebih kecil dari 128 akan diubah menjadi hitam (0). Dengan cara ini, gambar menjadi sangat sederhana karena hanya menampilkan dua tingkat warna, sehingga pola atau bentuk objek lebih mudah dikenali.

3. Konversi Grayscale ke m-Bit  
Gambar grayscale normalnya memiliki 8-bit, artinya setiap pixel bisa punya 256 tingkat abu-abu (dari 0 sampai 255). Kalau dikonversi ke m-bit, jumlah tingkat abu-abu dikurangi sehingga lebih sedikit. Misalnya, kalau diubah ke 4-bit maka hanya ada 16 tingkat abu-abu, sehingga gambar terlihat lebih sederhana dengan gradasi yang lebih kasar. Proses ini disebut quantization, yaitu membagi nilai pixel ke dalam kelompok tertentu sesuai jumlah bit yang dipilih. Tujuannya bisa untuk kompresi data atau memperlihatkan efek visual tertentu dengan mengurangi detail halus.

4. Pengaturan Brightness (Kecerahan)  
Brightness adalah proses mengubah tingkat terang atau gelap pada gambar dengan cara menambahkan atau mengurangi nilai intensitas pixel. Jika nilai brightness ditambah, maka seluruh pixel akan bergeser ke arah lebih terang sehingga gambar terlihat lebih cerah. Sebaliknya, jika nilai brightness dikurangi, pixel akan bergeser ke arah lebih gelap sehingga gambar tampak lebih redup. Rumus sederhananya adalah nilai baru = nilai lama + konstanta brightness, di mana konstanta bisa positif (menambah terang) atau negatif (mengurangi terang). Dengan cara ini, kita bisa mengatur pencahayaan gambar agar sesuai kebutuhan, misalnya memperjelas gambar yang terlalu gelap atau menurunkan kecerahan gambar yang terlalu terang.

5. Pengaturan Kontras  
Kontras adalah cara untuk mengatur seberapa jelas perbedaan antara bagian terang dan bagian gelap pada sebuah gambar. Jika kontras ditingkatkan, maka area terang akan terlihat lebih terang dan area gelap akan terlihat lebih gelap, sehingga detail gambar lebih menonjol. Sebaliknya, jika kontras diturunkan, perbedaan antara terang dan gelap menjadi lebih kecil sehingga gambar tampak datar atau kusam. Secara teori, pengaturan kontras dilakukan dengan mengalikan nilai intensitas pixel dengan faktor kontras tertentu. Faktor lebih dari 1 membuat kontras meningkat, sedangkan faktor kurang dari 1 membuat kontras menurun.

6. Gray-Scale Histogram  
Histogram pada gambar grayscale adalah grafik yang menunjukkan jumlah pixel untuk setiap tingkat keabuan dari 0 sampai 255. Dengan melihat histogram, kita bisa mengetahui apakah gambar lebih banyak bagian gelap atau terang. Jika grafik lebih banyak di sisi kiri, berarti gambar dominan gelap; jika lebih banyak di sisi kanan, berarti gambar dominan terang. Kalau grafik menumpuk di satu area saja, gambar disebut low contrast karena variasi warnanya sedikit. Sebaliknya, jika grafik menyebar merata di seluruh rentang, gambar disebut high contrast karena perbedaan terang-gelapnya jelas. Histogram ini sangat berguna untuk menganalisis kualitas gambar dan menjadi dasar untuk teknik perbaikan citra seperti histogram equalization.

7. Histogram Equalization  
Histogram equalization adalah teknik untuk memperbaiki kualitas gambar dengan cara meratakan distribusi tingkat keabuan (0–255) agar tidak terlalu menumpuk di bagian gelap atau terang saja. Jika sebuah gambar awalnya didominasi oleh pixel gelap, histogramnya akan cenderung di sisi kiri; sebaliknya, jika didominasi pixel terang, histogramnya akan cenderung di sisi kanan. Dengan histogram equalization, distribusi pixel diubah menggunakan perhitungan kumulatif sehingga nilai intensitas tersebar lebih merata di seluruh rentang 0–255. Hasilnya, gambar menjadi lebih jelas, kontras meningkat, dan detail yang sebelumnya kurang terlihat menjadi lebih tampak.


Nama Referensi/jurnal
Pewarnaan Citra Grayscale dengan Histogram 
Specification

Stefanus Gusega Gunawan / 13518149 
Program Studi Teknik Informatika 
Sekolah Teknik Elektro dan Informatika 
Institut Teknologi Bandung, Jalan Ganesha 10 Bandung 
E-mail: gunawanstefanus006@gmail.com  
