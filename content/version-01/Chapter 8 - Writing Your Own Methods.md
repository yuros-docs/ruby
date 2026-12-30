---
date: 2026-12-28T09:10:00+07:00
title: Chapter 8 - Writing Your Own Methods
group: Ruby
sorts: 8
terms: "programing"
owner: Ardita Indah Pramesti
description: "Membahas cara membuat dan menggunakan metode sendiri dalam Ruby, termasuk penggunaan parameter, variabel lokal, serta nilai yang dikembalikan oleh metode." 
---

## General
### 1. Creating Methods
Jika suatu program memiliki perintah yang sama di beberapa bagian, kita dapat membuat metode untuk menjalankan perintah tersebut. Dalam Ruby, metode yang dapat digunakan adalah `def` dan diakhiri dengan `end`. 

Contoh: 
> def sayMoo  
>   puts 'mooooooo...'  
> end  

Kode tersebut membuat metode bernama `sayMoo`. Namun, metode tersebut belum dijalankan samapai pengguna memanggilnya. Untuk menjalankannya, pengguna perlu menulis nama kode tersebut. 

Contoh:
> def sayMoo  
>   puts 'mooooooo...'  
> end  
> 
> sayMoo  
> sayMoo  
> puts 'coin-coin'  
> sayMoo  
> sayMoo  

Output: 
> mooooooo...  
> mooooooo...  
> coin-coin  
> mooooooo...  
> mooooooo...  

Metode dapat dipanggil berkali-kali sehingga perintah di dalanya tidak perlu ditulis ulang. Nama metode umumnya diawali huruf kecil, seperti nama variabel. 

### 2. Method Parameters 
Parameter adalah nilai yang diberikan kepada metode agar metode dapat menjalankan tugas sesuai nilai tersebut. Hanya terdapat beberapa metode yang membutuhkan parameter. 

Contoh: 
> def sayMoo numberOfMoos  
>   puts 'mooooooo...'*numberOfMoos  
> end  
>   
> sayMoo 3  
> puts 'oink-oink'  
> sayMoo  # This should give an error because the parameter is missing.

Output: 
> mooooooo...mooooooo...mooooooo...  
> oink-oink  
> #<ArgumentError: wrong number of arguments (given 0, expected 1)>

`numberOfMoos` adalah variabel yang menunjuk pada parameter yang diberikan, ketika `sayMoo 3` dipanggil, nilai `3` diberikan kepada `numberOfMoos`. Teks `'mooooooo...'` dikalikan dengan angka tersebut sehingga ditampilkan sebanyak tiga kali. Parameter bersifat wajib jika metode membutuhkannya. Jika tidak diberikan, Ruby menghasilkan kesalahan `ArgumrntError`.  
Dalam pemrograman, paarameter dapat diibaratkan seperti kata keterangan (*adverb*) atau objek langsung (*direct object*) dalam bahasa Inggris. Parameter menjelaskan bagaimana suatu metode dijalankan atau menentukan objek yang akan diproses. 

### 3. Local variables
Variabel lokal adalah variabel yang hanaya dapat digunkan di dalam bagian tempat variabel tersebut dibuat, misalnya di dalam suatu metode. Variabel tersebut tidak dapat diakses secara langsung dari luar metode. 

Contoh: 
> def doubleThis num  
>   numTimes2 = num*2  
>   puts num.to_s+' doubled is '+numTimes2.to_s  
> end  
>   
> doubleThis 44  

Output: 
> 44 doubled is 88  

`num` dan `nutTimes2` merupakan variabel lokal dalma metode `doubleThis`. Jika variabel lokal diakses dari luar metode, Ruby akan menghasilkan kesalahan karena variabel tersebut hanya berlaku di dalam metode. 

> def doubleThis num
>   numTimes2 = num*2
>   puts num.to_s+' doubled is '+numTimes2.to_s
> end
> 
> doubleThis 44
> puts numTimes2.to_s
> 44 doubled is 88
> #<NameError: undefined local variable or method `numTimes2' for #<StringIO:0x00007fc89a08a880>>

Baris terkahir akan menghasilkan `NameError` karena `numTimes2` tidak dapat diakses dari luar metode. Variabel lokal juga membantu mencegah perubahan variabel di luar metode secara tidak sengaja. 

### 4. Return Values
Metode dapat mengembalikan suatu nilai setelah dijalankan. Nilai tersebut dapat disimpan dalam variabel atau digunakna dalam perintah lain. Contohnya, metode `gets` mengembalikan teks yang dimasukkan pengguna, sedangkan operasi `5 + 3` mengembalikan angka `8`. PErlu dibedakan antar mengembalikan nilai dan menampilkan output. Metode `puts` menampilkan teks ke layar, tapi nilai kembaliannya adalah `nil`.

Contoh: 
> returnVal = puts 'This puts returned:'  
> puts returnVal

Output: 
> This puts returned:

Setiap metode selalu mengembalikan suatu nilai. Secara default, nilai yang dikemblikan adalah hasil dari baris terakhir yang dijalankan dalam metode tersebut. 

Contoh:
> def sayMoo numberOfMoos  
>   puts 'mooooooo...'*numberOfMoos  
>   'yellow submarine'  
> end  
>
> x = sayMoo 2  
> puts x  

Output: 
> mooooooo...mooooooo...  
> yellow submarine  

Metode tersebut menampilkan suara moo sesuai jumlah yang dimasukkan, metode menampilkan suara moo sebanyak dua kali dan mengembalikan teks `yellow submarine` untuk disimpan ke dalam variabel `x`. 

Nilai kembalian juga dapat digunakan dalam metode lain. Contohnya, metode `ask` dibuat untuk mengajukan pertanyaan dan mengembalikan nilai `true` jika pengguna menjawab `yes`, atau `false` jika menjawab `no`. Metode ini menggunakan perulangan `while` agar pertanyaan diulang sampai pengguna memberikan jawaban yang sesuai. 

Contoh: 
> def ask question  
>  goodAnswer = false  
>  while (not goodAnswer)  
>     puts question  
>     reply = gets.chomp.downcase   
>   
>     if (reply == 'yes' or reply == 'no')  
>       goodAnswer = true  
>       if reply == 'yes'  
>         answer = true  
>       else  
>         answer = false  
>       end  
>     else  
>       puts 'Please answer "yes" or "no".'  
>     end  
>   end  
>   
>   answer  # This is what we return (true or false).  
> end  
> 
> puts 'Hello, and thank you for...'  
> puts  
> 
> ask 'Do you like eating tacos?'          # We ignore this return value.  
> ask 'Do you like eating burritos?'  
> wetsBed = ask 'Do you wet the bed?'       # We save this return value.  
> ask 'Do you like eating chimichangas?'  
> ask 'Do you like eating sopapillas?'  
> ask 'Do you like eating tamales?'  
> puts 'Just a few more questions...'  
> ask 'Do you like drinking horchata?'  
> ask 'Do you like eating flautas?'  
>   
> puts
> puts 'DEBRIEFING:'  
> puts 'Thank you for...'  
> puts  
> puts wetsBed  

Output: 
> Hello, and thank you for...   
>   
> Do you like eating tacos?  
> yes  
> Do you like eating burritos?  
> yes  
> Do you wet the bed?  
> no way!  
> Please answer "yes" or "no".  
> Do you wet the bed?  
> NO  
> Do you like eating chimichangas?  
> yes  
> Do you like eating sopapillas?  
> yes  
> Do you like eating tamales?  
> yes  
> Just a few more questions...  
> Do you like drinking horchata?  
> yes  
> Do you like eating flautas?  
> yes  
>   
> DEBRIEFING:  
> Thank you for...  
>   
> false  

Metode `ask` kemudian digunakan untuk mengajukan beberapa pertanyaan. Nilai kembalian dari salah satu pertanyaan dapat disimpan ke dalam variabel `wetsBed` dan ditampilkan kembali pada akhir program. Dengan menggunakan meetode `ask`, program menjadi lebih singkat karena pertanyaan dapat dajukan berulang kali tanpa harus menulis ulang seluruh perintah. Selain itu, nilai kembalian metode dapat disimpan dan digunakan kembali dalam program. 


## Attribute
| Attribute | Description |  
| --- | --- |
| Method |	Kumpulan perintah yang dapat dipanggil kembali |
| def |	Membuat atau mendefinisikan metode |
| end |	Mengakhiri definisi metode 
| Parameter |	Nilai yang diberikan kepada metode |
| Argument |	Nilai aktual yang diberikan ketika metode dipanggil |
| Local | Variable	Variabel yang hanya berlaku dalam ruang lingkup tertentu |
| Return | Value	Nilai yang dikembalikan oleh metode |
| puts |	Menampilkan teks ke layar dan mengembalikan nil |
| gets |	Menerima masukan pengguna |
| ArgumentError |	Kesalahan akibat jumlah argumen tidak sesuai |
| NameError |	Kesalahan ketika variabel atau metode tidak dikenali |
| true dan false |	Nilai Boolean untuk menyatakan benar atau salah |

## Example


###  code snipet 1 - Membuat Metode Sederhana
Code: 
```
> def sayHello  
>   puts 'Hello, Ruby!'  
> end 
> 
> sayHello
```
Output: 
> Hello, Ruby!

###  code snipet 2 - Metode dengan Parameter
Code: 
```
> def greet name  
>   puts 'Hello, ' + name + '!'  
> end  
> 
> greet 'Ren"
```
Output: 
> Hello, Ren!

###  code snipet 3 - Menghitug Luas Persegi
Code: 
```
> def squareArea side  
>   side * side  
> end  
> 
> puts squareArea 5
```
Output: 
> 25 

###  code snipet 4 - Menggunakan Variabel Lokal
Code: 
```
> def doubleNumber number  
>   result = number * 3  
>   puts result  
> end  
> 
> doubelNumber 9
```
Output:
> 27
 
###  code snipet 5 - Mengembalikan Nilai dari Metode
Code: 
```
> def addNumbers a, b  
>   a + b  
> end
> 
> result = addNumbers 20 + 5  
> puts result
```
Output: 
> 25

## Security and Privacy
Chapter ini tidak membahas tentang keamanan dan privasi, melainkan berfokus pada pembuatan metode, penggunaan parameter, variabel lokal, dan nilai kembalian 



## Technical Summary
Chapter 8 membahas cara membuat metode sendiri menggunakan `def` dan `end`. Metode dapat menerima parameter, menggunakan variabel lokal, serta mengembalikan nilai setelah dijalankan. Penggunaan metode membantu mengurangi pengulangan kode dan membuat program lebih terstruktur. 


## Spesifications
- Bahasa pemrograman: Ruby
- Definisi metode: `def...end`
- Parameter: Nilai yang diterima metode
- Variabel: Variabel lokal
- Nilai kembalian: Return value
- Nilai boolean: `true` dan `false`
- Penanganan kesalahan: `ArgumentError`, `NameError`
- Perulangan: `while`


## Compability
| Aspect |	Description |
| --- | --- |
| Built-in Features	| Metode merupakan fitur bawaan Ruby sehingga dapat digunakan tanpa pustaka tambahan |
| Program Usage |	Metode dapat dipanggil dalam berbagai program Ruby |
| Other Features	| Metode dapat digunakan bersama fitur lain seperti variabel, array, dan perulangan |


## Reference

- Pine, C. (2004). Chapter 8: Writing Your Own Methods. In Learn to Program. https://pine.fm/LearnToProgram/chap_08.html
