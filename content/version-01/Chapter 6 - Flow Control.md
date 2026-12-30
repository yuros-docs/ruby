---
date: 2026-12-28T09:00:00+07:00
title: Chapter 6 - Flow Control
group: Ruby
sorts: 6
terms: "programing"
owner: Ardita Indah Pramesti
description: "Membahas pengendalian alur program menggunakan perbandingan, percabangan, perulangan, dan operator logika untuk membuat program mengambil keputusan berdasarkan kondisi tertentu" 
---

## General
### 1. Metode Perbandingan
Digunakan untuk membandingan dua objek atau nilai. Hasil perbandingan berupa true (benar) dan false (salah).

Contoh: 
> puts 1 > 2  
> puts 1 < 2  
>
> puts 5 >= 5  
> puts 5 <= 4  
> 
> puts 1 == 1  
> puts 2 != 1  

Output:
> false  
> true  
> 
> true  
> false  
> 
> true  
> true  

Tanda `=` digunakan untuk memberikan nilai pada variabel, sedangkan tanda `==` digunakan untuk membandingkan dua nilai. Perbandingan juga dapat digunakan pada teks berdasarkan urutan alfabetis seperti dalam kamus. 

Contoh: 
> puts 'cat' < 'dog'

Output: 
> true

Komputer menempatkan huruf kapital sebelum huruf kecil. Karena itu, penggunaan downcase. upcase, capitalize diperlukan jika ingin membandingkan berdasarkan urutan alfabetis. Metode perbandingan tidak memberikan string `'true'` dan `'false'`. Mereka memberikan objek khusus yang `true` dan `false`. 

### 2. Branching
Percabangan merupakan konsep sederhana, tapi sangat kuat yang bertindak berdasarkan kondisi tertentu. Jika kondisi pada `if` bernilai benar, perintah di dalamnya akan dijalankan. Jika salah, perintah aka dilewati. 

Contoh:
> puts 'Hello, what\'s your name?'  
> name = gets.chomp  
> puts 'Hello, ' + name + '.'  
> if name == 'Chris'  
>   puts 'What a lovely name!'  
> end

Output: 
> Hello, what's your name?  
> Chris  
> Hello, Chris.  
> What a lovely name!  

Jika pengguna memasukkan nama lain, program akan tetap menyapa, tapi tidak menampilkan kalimat pujian karena kondisi tidak terpenuhi. Untuk menjalankan perintah lain ketika kondisi salah, gunakan `else`.

Contoh:
> puts 'I am a fortune-teller.  Tell me your name:'  
> name = gets.chomp  
> if name == 'Chris'  
>   puts 'I see great things in your future.'  
> else  
>   puts 'Your future is... Oh my!  Look at the time!'  
>   puts 'I really have to go, sorry!'  
> end  

Output: 
> I am a fortune-teller.  Tell me your name:  
>   Chris  
> I see great things in your future.

Jika menggunakan nama lain, maka output yang dihasilkan seperti ini:
> I am a fortune-teller.  Tell me your name:  
> Ringo  
> Your future is... Oh my!  Look at the time!  
> I really have to go, sorry!

Percabangan juga dapat dibuat di dalam percabangan lain.

Contoh: 
> puts 'Hello, and welcome to 7th grade English.'  
> puts 'My name is Mrs. Gabbard.  And your name is...?'  
> name = gets.chomp  
>
> if name == name.capitalize  
>   puts 'Please take a seat, ' + name + '.'  
> else  
>   puts name + '?  You mean ' + name.capitalize + ', right?'  
>   puts 'Don\'t you even know how to spell your name??'  
>   reply = gets.chomp  
>  
>   if reply.downcase == 'yes'  
>     puts 'Hmmph!  Well, sit down!'  
>   else  
>     puts 'GET OUT!!'  
>   end  
> end  

Output: 
> Hello, and welcome to 7th grade English.  
> My name is Mrs. Gabbard.  And your name is...?  
> chris  
> chris?  You mean Chris, right?  
> Don't you even know how to spell your name??  
> yes  
> Hmmph!  Well, sit down!  

Dalam membuat percabangan, penulisan `if`, `else`, dan `end` perlu diperhatikan agar susunan program tidak membingungkan. Tanda `#` digunakan untuk menambahkan komentar yang berfungsi sebagai catatan dan tidak dijalankan oleh komputer.  

Contoh: 
> puts 'Hello, and welcome to 7th grade English.'  
> puts 'My name is Mrs. Gabbard.  And your name is...?'  
> name = gets.chomp  
>
>  if name == name.capitalize  
>       #  She's civil.  
>  else  
>       #  She gets mad.  
> end

### 3. Looping 
Perulangan digunakan untu menjalankan perintah yang sama secara berulang. Perintah akan terus dijalankan selama kondisi masih benar menggunakan program `while`.

Contoh: 
> command = ''  
>   
> while command != 'bye'  
>   puts command  
>   command = gets.chomp  
> end  
>   
> puts 'Come again soon!'

Output: 
> Hello?  
> Hello?  
> Hi!  
> Hi!  
> Very nice to meet you.  
> Very nice to meet you.  
> Oh... how sweet!  
> Oh... how sweet!  
> bye  
> Come again soon!

Program akan terus mengulang sampai pengguna mengetik `bye`. Setelah itu, perulangan akan berhenti dan program akan menampilkan pesan `Come again soon!`. Perulangan yang tidak memiliki kondisi berhenti dapat menyebabkan *infinite loop* atau perulangan tanpa henti pengguna cukup tahan tombol dan tekan `ctrl + c` untuk menghentikan perulangan. 

### 4. A Little Bit of Logic
Logika diperlukan untuk menggabungkan beberapa kondisi atau membalikkan nilai suatu kondisi. Salah satu prinsip dalam pemrograman adalah DRY (Don't Repeat Yourself), yaitu untuk menghindari penulisan perintah yang sama secara berulang.

Contoh: 
> puts 'Hello, what\'s your name?'  
> name = gets.chomp  
> puts 'Hello, ' + name + '.'  
> if (name == 'Chris' or name == 'Katy')  
>   puts 'What a lovely name!'  
> end

Output: 
> Hello, what's your name?  
> Katy   
> Hello, Katy.  
> What a lovely name!

Program tersebut menggunakan `or` agar dua nama berbada dapat memuhi satu kondisi yang sama tanpa harus mengulang perintah.

Contoh operator logis menggunakan `and` dan `not`:
> iAmChris  = true  
> iAmPurple = false  
> iLikeFood = true  
> iEatRocks = false  
> 
> puts (iAmChris  and iLikeFood)  
> puts (iLikeFood and iEatRocks)  
> puts (iAmPurple and iLikeFood)  
> puts (iAmPurple and iEatRocks)  
> puts  
> puts (iAmChris  or iLikeFood)  
>  puts (iLikeFood or iEatRocks)    
> puts (iAmPurple or iLikeFood)  
> puts (iAmPurple or iEatRocks)  
> puts  
> puts (not iAmPurple)  
> puts (not iAmChris )  

Output: 
> true  
> false  
> false  
> false  
>   
> true  
> true  
> true  
> false  
>   
> true  
> false  

Penggunakan `or` dalam program berbeda dengan penggunaan sehari-hari. Dalam Ruby, `or` bernilai benar jika salah satu atau kedua kondisi benar. 


## Attribute
| Attribute | Description |  
| --- | --- |
| Flow Control | Pengendalian alur program |
| Comparison | Membandingkan dua nilai |
| Boolean |	Nilai logika true dan false |
| > |	Lebih besar dari |
| < |	Lebih kecil dari |
| >= |	Lebih besar atau sama dengan |
| <=	| Lebih kecil atau sama dengan |
| ==	| Sama dengan|
| != |	Tidak sama dengan|
| if |	Percabangan berdasarkan kondisi|
| else |	Perintah alternatif ketika kondisi salah|
| end |	Mengakhiri blok program|
| while |	Menjalankan perulangan selama kondisi benar|
| and |	Operator logika DAN|
| or |	Operator logika ATAU|
| not |	Membalikkan nilai logika|
| # |	Menambahkan komentar|
| DRY |	Prinsip menghindari pengulangan perintah|

## Example


###  code snipet 1 - Membandingkan Dua Angka
Code: 
```
> number1 = 20  
> number2 = 10  
> 
> puts number1 > number2  
> puts number1 == number2
```
Output:
> true  
> false

###  code snipet 2 - Menentukan Bilangan Positif atau Negatif
Code:
```
> number = -5  
> 
> if number >= 0  
>    puts 'Positive number'  
> else  
>    puts 'Negative number'  
> end
```
Output:
> Negative number

###  code snipet 3 - Menentukan Kelulusan 
Code: 
```
> score = 85  
> 
> if score >= 75  
>    puts 'You passed!'  
> else  
>    puts 'You failed!'  
> end
```
Output:
> You passed!

###  code snipet 4 - Perulangan Angka 1 sampai 5
Code: 
```
> number = 1  
> 
> while number <= 5  
>    puts number  
>    number = number + 1  
> end
```
Output:
> 1  
> 2  
> 3  
> 4  
> 5

###  code snipet 5 - Menggunakan Operator Logika
Code: 
```
> age = 25  
> has_id = true  
>  
> if age >= 17 and has_id  
>   puts 'You can enter.'  
> else  
>   puts 'You cannot enter.'  
> end
```
Output: 
> You can enter.

## Security and Privacy
Chapter ini tidak membahas tentang keamanan dan privasi, melainkan berfokus pada pengendalian alur program melalui perbandingan, percabangan, perulangan, dan operator logika. 


## Technical Summary
Chapter 6 membahas *flow control* untuk mengatur jalannya program berdasarkan kondisi tertentu, meliputi oprator perbandingan yang menghasilkan nilai Boolean, percabangan menggunakan `if` dan `else`, perulangan menggunakan `while`, serta operator logika `and`, `or`, dan `not`, serta mengenalkan prinsip DRY untuk menghindari pengulangan perintah. 


## Spesifications
- Bahasa pemrograman: Ruby
- Tipe data: Boolean, String, Integer
- Nilai logika: true dan false
- Operator perbandingan: `>`, `<`, `>=`, `<=`, `==`, `!=`
- Percabangan: `if`, `else`, `end`
- Perulangan: `while`
- Operator logika: `and`, `or`, `not`
- Komentar: `#`


## Compability
| Aspect	| Description |
| --- | --- |
| Built-in Syntax |	Flow control merupakan bagian dari sintaks dasar Ruby |
| Variables and Data Types	| Percabangan, perulangan, dan operator logika dapat digunakan bersama variabel dan tipe data |
| Methods and Operations	| Fitur tersebut dapat digunakan bersama metode dan operasi matematika untuk membangun program yang lebih interaktif dan dinamis |


## Reference

- Pine, C. (2004). Chapter 6: Flow Control. In Learn to Program. https://pine.fm/LearnToProgram/chap_06.html
