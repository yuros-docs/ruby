---
date: 2026-12-28T08:50:00+07:00
title: Chapter 4 - Mixing It Up
group: Ruby
sorts: 4
terms: programing
owner: Ardita Indah Pramesti
description: "Membahas cara menggabungkan dan mengolah berbagai jenis data dalam Ruby, termasuk konversi angka dan teks, penggunaan input pengguna, serta penghapusan karakter Enter menggunakan `chomp`."
---

## General
### 1. Conversions
Ruby tidak dapat langsung menjumlahkan angka dengan teks karena memiliki jenis data berbeda. Untuk mengatasinya, Ruby menyediakan metode konversi:  
    - `to_s` : mengubah nilai menjadi teks  
    - `to_i` : mengubah nilai menjadi bilangan bulat   
    - `to_f` : mengubah nilai menjadi bilangan desimal. 

Contoh:
> var1 = 2  
> var2 = '5'  
> 
> puts var1.to_s + var2  
> puts var1 + var2.to_i  

Ouput: 
> 25  
> 7 

Metode konversi mengubah bentuk nilai daat digunakan, tapi tidak mengubah nilai asli variabel.  
Contoh:
> puts '15'.to_f  
> puts '99.999'.to_f  
> puts '99.999'.to_i  
> puts ''  
> puts '5 is my favorite number!'.to_i  
> puts 'Who asked you about 5 or whatever?'.to_i  
> puts 'Your momma did.'.to_f  
> puts ''  
> puts 'stringy'.to_s  
> puts 3.to_i

Output:
> 15.0  
> 99.999  
> 99
> 
> 5  
> 0  
> 0.0
> 
> stringy  
> 3

`to_i` mengambil angka yang terdapat di awal teks dan mengabaikan bagian yang tidak dikenali. Jika teks diawali huruf, hasil konversinya menjadi 0

### 2. Another Look at puts
puts digunakan untuk menampilkan nilai ke layar. Sebelum menampilkan suatu objek, ruby secara otomatis menggunakan `to_s` untuk mengubahnya menjadi teks.  
Contoh: 
> puts 20  
> puts 20.to_s  
> puts '20'  

Ouput: 
> 20  
> 20  
> 20  

### 3. The methods gets and chomp
`gets` digunakan untuk menerima masukkan dari pengguna melalui keyboard. Hasilnya selalu berupa teks dan proses inoput berhenti ketika pengguna menekan Enter.   
Contoh: 
> puts gets  
Jika pengguna memasukkan Is there an echo in here?, program akan menampilkan kembali teks tersebut.

Metode `gets` juga dapat digunakan untuk membuat program interaktif.

Contoh: 
> puts 'Hello there, and what\'s your name?'  
> name = gets  
> puts 'Your name is ' + name + '?  What a lovely name!'  
> puts 'Pleased to meet you, ' + name + '.  :)'  

Output: 
> Hello there, and what's your name?  
> Chris  
> Your name is Chris  
> ?  What a lovely name!  
> Pleased to meet you, Chris  
> .  :)  

Namun, gets juga menyimpan karakter Enter di akhir masukkan. Untuk menghapusnya, gunakan metode `chomp`.  

Contoh setelah menggunakan chomp: 
> puts 'Hello there, and what\'s your name?'  
> name = gets.chomp  
> puts 'Your name is ' + name + '?  What a lovely name!'  
> puts 'Pleased to meet you, ' + name + '.  :)'  

Output: 
> Hello there, and what's your name?  
> Chris  
> Your name is Chris?  What a lovely name!  
> Pleased to meet you, Chris.  :)

Dengan chomp, karakter Enter di akhir masukkan dihapus sehingga hasil tampilannya lebih rapi. 


## Attribute

| Attribute | Description |
| --- | --- |
| Conversion | Proses mengubah tipe data |
| to_s | Mengubah nilai menjadi string |
| to_i | Mengubah nilai menjadi bilangan bulat |
| to_f | Mengubah nilai menjadi bilangan desimal |
| puts | Menampilkan nilai ke layar |
| gets | Menerima masukan dari pengguna |
| chomp | Menghapus karakter Enter di akhir masukan |
| String | Tipe data berupa teks |
| Integer | Tipe data bilangan bulat |
| Float | Tipe data bilangan desimal |


## Example


###  code snipet 1 - Konversi Angka Menjadi Teks
Code: 
```
> number = 9  
> text = 8
> 
> puts number.to_s + text
```
Output: 
> 98

###  code snipet 2 - Konversi Teks Menjadi Angka
Code:
```
> number = '20'
> 
> puts number.to_i + 15
```
Output: 
> 35

###  code snipet 3 - Konversi ke Bilangan Desimal
Code:
```
> number = '20'
>
> puts number.to_i + 15
```
Output: 
> 35

###  code snipet 4 - Meminta Nama Pengguna
Code:
```
> puts 'What is your name?'  
> name = get.chomp
> 
> puts 'Hello, ' + name + '!'
```
Output: 
> what is your name?  
> Ren  
> Hello, Ren!

###  code snipet 5 - Menambahkan Angka Favorit
Code:
```
> puts "what is your favorite number?'  
> number = gets.chomp.to_i
> 
> new_number = number + 1
> 
> puts 'I think ' + new_number.to_s + ' is bigger and better favorite number.'
```
Output: 
> What is your favorite number?  
> 7  
> I think 8 is a bigger and better favorite number. 

## Security and Privacy
Chapter ini berfokus pada pembahasan konversi tipe data serta penggunaan input pengguna melalui `gets` dan `chomp`.


## Technical Summary
Chapter 4 membahas cara menggabungkan berbagai jenis data dalam Ruby melalui metode konversi `to_s`, `to_i`, dan `to_f`. Selain itu, perintah `puts` digunakan untuk menampilkan nilai, `gets` untuk menerima masukan pengguna, serta `chomp` untuk menghapus karakter Enter di akhir masukan. 


## Spesifications
- Bahasa pemrograman: Ruby
- Tipe data: String, Integer, dan Float
- Konversi ke String: to_s
- Konversi ke Integer: to_i
- Konversi ke Float: to_f
- Perintah Output: puts
- Perintah Input: gets
- Pengolahan Input: chomp


## Compability
| Aspect	| Description |
| --- | --- |
| Built-in Methods	| Metode konversi, input, dan output merupakan bagian dari fitur dasar Ruby |
| Variables and Operations |	Metode tersebut dapat digunakan bersama variabel, string, dan operasi matematika dalam program Ruby |


## Reference

- Pine, C. (2004). Chapter 4: Mixing It Up. In Learn to Program. https://pine.fm/LearnToProgram/chap_04.html
