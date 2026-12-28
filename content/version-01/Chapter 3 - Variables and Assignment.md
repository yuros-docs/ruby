---
date: 2026-12-28
title: Chapter 3 - Variables and Assignment
group: Ruby
sorts: 3
terms: Ruby, Variables, Assignment, Value, String, Integer
owner: Ardita Indah Pramesti
description: Membahas variabel sebagai tempat menyimpan nilai, penggunaan variabel dalam program, perubahan nilai, serta penyalinan nilai dari satu variabel ke variabel lainnya. 
---

## General
Variabel merupakan nama yang digunakan untuk menyimpan suatu nilai agar dapat digunakan kembali dalam program. Proses menyimpan nilai ke dalam variabel disebut Assignment. 

### 1. Variables
Ketika menggunakan [puts], Ruby akan menampilkan nilai yang diberikan. Namun, jika ingin menggunakan nilai tersebut kembali, kita dapat menyimpannya ke dalam sebuah variabel. Variabel merupakan nama yang digunakan untuk menyimpan suatu nilai. Nama variabel dapat terdiri dari huruf dan angka, tetapi harus diawali dengan huruf kecil.  
Contoh:  
> myString = '...you can say that again...'  
> puts myString  
> puts myString  

Output:  
> ...you can say that again...  
> ...you can say that again...

Nama variabel dapat terdiri dari huruf dan angka, tetapi karakter pertamanya harus berupa huruf kecil. 

### 2. Variabel Menunjuk pada Nilai
Variabel dapat dianggap sebagai penunjuk terhadap nilai yang disimpan. Ketika variabel digunakan, program akan mengambil nilai yang ditunjuk oleh variabel tersebut.  
Contoh:  
> name = 'Patricia Rosanna Jessica Mildred Oppenheimer'  
> puts 'My name is ' + name + '.'  
> puts 'Wow!  ' + name + ' is a really long name!'  

Output: 
> My name is Patricia Rosanna Jessica Mildred Oppenheimer.  
> Wow!  Patricia Rosanna Jessica Mildred Oppenheimer is a really long name!

Dengan variabel, kita tidak perlu menuliskan teks yang panjang berulang kali. 

### 3. Mengubah Nilai Variabel
Nilai yang disimpan dalam variabel dapat diganti kapan saja. Ketika variabel diberi nilai baru, nilai sebelumnya akan digantikan.  
Contoh:  
> composer = 'Mozart'  
> puts composer + ' was "da bomb", in his day.'       
> composer = 'Beethoven'  
> puts 'But I prefer ' + composer + ', personally.'  

Output: 
> Mozart was "da bomb", in his day.  
> But I prefer Beethoven, personally.  

Ketika nilai variabel [composer] diubah, penggunaan berikutnya akan mengacu pada nilai yang baru. 

### 4. Variabel Menyimpan Berbagai Jenis Nilai
Contoh:
> var = 'just another ' + 'string'  
> puts var
> 
> var = 5 * (1+2)  
> puts var

Output: 
> just another string  
> 15

Variabel dapat menyimpan nilai string maupun hasil operasi matematika. 

### 5. Variabel dan Penyalinan Nilai 
Variabel dapat diberi nilai dari variabel lain. Namun, variabel tersebut tidak secara langsung menunjuk pada variabel asal, melainkan menerima nilai yang sedang disimpan di dalamnya.  
Contoh: 
> var1 = 8  
> var2 = var1  
> puts var1  
> puts var2  
> 
> puts ''  
> 
> var1 = 'eight'  
> puts var1  
> puts var2  

Output: 
> 8  
> 8  
> 
> eight  
> 8

Ketika [var2 = var1] dijalankan, [var2] menerima nilai [8]. Saat nilai [var1] diubah menjadi ['eight'], nilai [var2] tetap [8] karena keduanya merupakan variabel yang berbeda. 

## Attribute
| Attribute | Description |
| --- | --- |
| Variabel | Nama untuk menyimpan nilai |
| Assignment | Proses memberikan nilai ke variabel |
| String | Nilai berupa teks |
| Integer | Nilai berupa bilangan bulat |
| = | Operator penugasan nilai |
| puts | Perintah untuk menampilkan nilai |
| var1, var2 | Contoh nama variabel |
| Value | Nilai yang disimpan dalam variabel |

## Example


###  code snipet 1 - Menyimpan Nilai dalam Variabel
Code: 
> Name = 'Ren'  
> puts name

Output: 
> Ren

###  code snipet 2 - Menggunakan Variabel dalam Kalimat
Code: 
> Name = 'Ren'  
> puts 'My name is ' + name'

Output: 
> My name is Ren

###  code snipet 3 - Mengubah Nilai Variabel 
Code: 
> pet = 'cat'  
> puts pet
> 
> pet = 'fox'  
> puts pet

Output: 
> cat    
> fox

###  code snipet 4 - Menyimpan Angka dalam Variabel
Code: 
> var = 'Learning'  
> puts var
> 
> var = 10 * (8 + 5)  
> puts var

Output: 
> Learning  
> 130

###  code snipet 5 - Menyalin Nilai dari Variabel Nilai
Code: 
> var1 = 23  
> var2 = var1  
> puts var1  
> puts var2  
> 
> puts ''
> 
> var1 = 'twenty-three'  
> puts var1  
> puts var2

Ouput: 
> 23  
> 23 
> 
> twenty-three  
> 239

## Security and Privacy
Chapter ini membahas penggunaan variabel dan penyimpanan nilai dalam program Ruby, tidak membahas keamanan dan privasi secara khusus. 


## Technical Summary
Chapter ini membahas variabel dan assignment dalam Ruby. Variabel digunakan untuk menyimpan nilai agar dapat dipanggil kembali dalam program. Nilai variabel dapat berupa string maupun angka, dapat diubah dengan memberikan  nilai baru, dan dapat disalin ke variabel lain tanpa membuat variabel tersebut mengikuti perubahan nilai pada variabel asal. 


## Spesifications
- Bahasa pemrograman: Ruby
- Tipe data: Variables dan Assignment
- Penugasan Nilai: =
- Tipe nilai: String dan Integer
- Perintah output: puts
- Aturan nama variabel: Diawali huruf kecil dan dapat diikuti huruf atau angka


## Compability
Variabel dapat digunakan bersama berbagai tipe data dan operasi dalam Ruby, sepeerti penggabungan string dan perhitungan matematika. Nilai variabel dapat digunakan kembali selama program berjalan. 


## Reference

- Pine, C. (2004). Chapter 3: Variables and Assignment. In Learn to Program. https://pine.fm/LearnToProgram/chap_03.html
