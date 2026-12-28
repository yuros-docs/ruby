---
date: 2026-12-28
title: Chapter 5 - More About Methods
group: Ruby
sorts: 5
terms: "programing"
owner: Ardita Indah Pramesti
description: Membahas penggunaan metode dalam Ruby untuk mengolah teks, mengatur posisi tulisan, melakukan operasi matematik, menghasilkan angka acak, serta menggunakan objek Math. 
---

## General
### 1. Understanding Methods
Metode adalah perintah yang melakukan tugas tertentu. Jika objek seperti teks dan nagka dianggap sebagai kata benda, metode dapat dianggap sebagai kata kerja. Metode dijalankan pada objek menggunakan tanda titik (.).

Contoh:
> puts 'hello '.+ 'world'  
> puts (10.* 9).+ 9

Output: 
> hello world  
> 99

Setiap metode dijalankan oleh suatu objek. Bahkan `puts` dan `gets` menggunakan objek khusus bernama `self`, yang merunjuk pada objek tempat program sedang berjalan. 

Contoh: 
> iCantBelieveIMadeAVariableNameThisLongJustToPointToA3 = 3  
> puts iCantBelieveIMadeAVariableNameThisLongJustToPointToA3  
> self.puts iCantBelieveIMadeAVariableNameThisLongJustToPointToA3

Output: 
> 3  
> 33

### 2. Fancy String Methods
Ruby memiliki berbagai metode untuk mengolah teks, seperti  reverse, length, upcase, downcase, center, ljust, dan rjust.

Contoh reverse:
> var1 = 'stop'  
> var2 = 'stressed'  
> var3 = 'Can you pronounce this sentence backwards?'
> 
> puts var1.reverse  
> puts var2.reverse  
> puts var3.reverse  
> puts var1  
> puts var2  
> puts var3

Output: 
> pots  
> desserts  
> ?sdrawkcab ecnetnes siht ecnuonorp uoy naC  
> stop  
> stressed  
> Can you pronounce this sentence backwards?  

Metode reverse menghasilkan teks baru yang terbalik tanpa mengubah teks aslinya. 

Contoh length:
> puts 'What is your full name?'  
> name = gets.chomp  
> puts 'Did you know there are ' + name.length +  
>      ' characters in your name, ' + name + '?'

Output: 
> What is your full name?  
> Christopher David Pine  
> Did you know there are 22 characters in your name, Christopher David Pine?

Metode length menghasilkan angka. Oleh karena itu, digunakan `to_s` agar hasilnya dapat digabungkan dengan teks. 

Contoh metode pengubah huruf (upcase/downcase/swapcase/capitalize):
> letters = 'aAbBcCdDeE'  
> puts letters.upcase  
> puts letters.downcase  
> puts letters.swapcase  
> puts letters.capitalize  
> puts ' a'.capitalize  
> puts letters

Output:
> AABBCCDDEE  
> aabbccddee  
> AaBbCcDdEe  
> Aabbccddee  
>    a   
> aAbBcCdDeE

Metode tersebut mengubha tampilan huruf tanpa mengubah hasil asli variabel letters. 

Contoh metode pengaturan posisi teks (center/ljust/rjust):
> lineWidth = 50  
> puts(                'Old Mother Hubbard'.center(lineWidth))  
> puts(               'Sat in her cupboard'.center(lineWidth))  
> puts(         'Eating her curds an whey,'.center(lineWidth))  
> puts(          'When along came a spider'.center(lineWidth))  
> puts(         'Which sat down beside her'.center(lineWidth))  
> puts('And scared her poor shoe dog away.'.center(lineWidth))

Output: 
>                 Old Mother Hubbard                
>                Sat in her cupboard                
>             Eating her curds an whey,             
>              When along came a spider             
>             Which sat down beside her             
>         And scared her poor shoe dog away.    

Metode tersebut digunakan untuk mengatur posisi teks berdasarkan lebar yang ditentukan. 

### 3. Higher Math
a. More Arithmetic  
Ruby memiliki beberapa operasi matematika tambahan, seperti `**`, `%`, `abs`.

Contoh: 
> puts 5**2  
> puts 5**0.5  
> puts 7/3  
> puts 7%3  
> puts 365%7  

Output:
> 25  
> 2.23606797749979  
> 2  
> 1  
> 1  

b. Random Numbers  
Metode `rand` digunakan untuk menghasilkan angka secara acak. Sementara itu, srand digunakan untuk menentukan *seed* agar urutan angka acak dapat dihasilkan kembali. 

Contoh: 
> srand 1776  
> puts(rand(100))  
> puts(rand(100))  
> puts(rand(100))  
> puts(rand(100))  
> puts(rand(100))  
> puts ''  
> srand 1776  
> puts(rand(100))  
> puts(rand(100))  
> puts(rand(100))  
> puts(rand(100))  
> puts(rand(100))  

Output:
> 24  
> 35  
> 36  
> 58  
> 70
> 
> 24  
> 35  
> 36  
> 58  
> 70

c. The Math Object  
Objek Math menyediakan konstanta dan metode matematika, seperti `Math::PI`, `Math::E`, `Math.cos`, `Math.tan`, `Math.log`, dan `Math.sqrt`. 

Contoh: 
> puts(Math::PI)  
> puts(Math::E)  
> puts(Math.cos(Math::PI/3))  
> puts(Math.tan(Math::PI/4))  
> puts(Math.log(Math::E**2))  
> puts((1 + Math.sqrt(5))/2)  

Output:
> 3.141592653589793  
> 2.718281828459045  
> 0.5000000000000001  
> 0.9999999999999999  
> 2.0  
> 1.618033988749895 


## Attribute
| Attribute | Description |
| --- | --- |
| Method | Perintah untuk melakukan tugas tertentu |
| self | Objek tempat program sedang berjalan |
| reverse | Membalik urutan karakter |
| length | Menghitung jumlah karakter |
| upcase | Mengubah huruf menjadi kapital |
| downcase | Mengubah huruf menjadi kecil |
| swapcase | Menukar huruf kapital dan kecil |
| capitalize | Mengubah huruf pertama menjadi kapital |
| canter | Mengatur teks rata tengah |
| ljust | Mengatur teks rata kiri |
| rjust | Mengatur teks rata kanan |
| ** | Menghitung pangkat |
| & | Menghitung sisa pembagian |
| abs | Menghasilkan nilai absolut |
| rand | Menghasilkan angka acak |
| srand | Menentukan seed angka acak |
| Math | Objek untuk operasi matematika |

## Example


###  code snipet 1 - Membalik Teks (revense)
Code: 
> word = 'Programming'  
> puts word.reverse

Output: 
> gnimmargorP

###  code snipet 2 - Menghitung Jumlah Karakter (length)
Code: 
> name = 'Ruby Programming'  
> puts name.length

Output: 
> 16

###  code snipet 3 - Mengubah Huruf (upcase dan downcase)
Code:
> word = 'learn Ruby'  
> 
> puts word.upcase  
> puts word.downcase

Output:
> LEARN RUBY  
> learn ruby

###  code snipet 4 - Menghitung Pangkat dan Sisa Pembagian
Code:
> puts 4**2  
> puts 10%3  
> puts (8-12).abs

Output: 
> 16  
> 1  
> 4

###  code snipet 5 - Menghasilkan Angka Acak (rand)
Code: 
> puts rand (10)  
> puts rand (100)

Output:
> 7  
> 42

## Security and Privacy
Chapter ini tidak secara khusus membahas keamanan dan privasi, pembahasan berfokus pada penggunaan metode untuk mengolah string, melakukan operasi matematika, dan menghasilkan angka acak.


## Technical Summary
Chapter 5 membahas berbagai metode dalam Ruby untuk mengolah teks dan angka, seperti `reverse`, `length`, `upcase`, dan `downcase` digunakan untuk memanipulasi teks. Metode pengaturan posisi teks, operator matematika tambahan, metode angka acak `rand` dan `srand`, sert objek `Math` untuk perhitungan matematika. 


## Spesifications
- Bahasa pemrograman: Ruby
- Tipe data: String, Integer, dan Float
- Metode sttring: `reverse`, `length`, `upcase`, `downcase`, `swapcase`, `capitalize`
- Metode posisi teks: `center`, `ljust`, `rjust`
- Operator matematika: `**`, `%`
- Metode matematika: `abs`, `Math.sqrt`, ` Math.cos`, `Math.tan`, `Math.log`
- Metode angka acak: `rand`, `srand`
- Konstanta math: `Math: :PI`, `Math: :E`

## Compability
Metode dalam bab ini merupakan fitr bawaan Ruby yang dapat digunakan pada objek string dan angka, metode tersebut dapat dikombinasikan dengan variabel, operasi matematika, serta perintah input dan output dalam program Ruby


## Reference

- Pine, C. (2004). Chapter 5: More About Methods. In Learn to Program. https://pine.fm/LearnToProgram/chap_05.html
