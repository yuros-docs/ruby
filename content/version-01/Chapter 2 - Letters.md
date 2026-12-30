---
date: 2026-12-28T08:40:00+07:00
title: Chapter 2 - Letters
group: Ruby
sorts: 2
terms: programing
owner: Ardita Indah Pramesti
description: "Membahas string atau kumpulan karakter, operasi penggabungan dan pengulangan string, perbedaan angka dengan string, serta penggunaan escape character dalam Ruby."
---

## General
Dalam pemrograman, kumpulan karakter disebut *string*. String tidak hanya terdiri dari huruf, tetapi juga dapat berisi tanda baca, angka, simbol, dan spasi. String terakhir merupakan *empty string*, yaitu string yang tidak berisi karakter apa pun. Untuk menampilkan string, kita perlu menggunakan perintah `puts`.  
Contoh:  
> puts 'Hello, world!'  
> puts ''  
> puts 'Good-bye.'  

Output:  
> Hello, world!
> 
> Good-bye.

### 1. Operasi String
Selain angka, operasi sederhana juga dapat dilakukan pada string. Salah satunya adalah menggabungkan dua string menggunakan operator `+`. 

Contoh:  
> puts 'I like ' + 'apple pie.'  
> puts 'I like' + ' apple pie.'  

Output:  
> I like apple pie.  
> I like apple pie.

Selain digabungkan, string juga dapat diulang menggunkaan operator `*` dengan bilangan.  
Contoh:  
> puts 'blink ' * 4

Output: 
> blink blink blink blink 

Operasi tersebut sama seperti penjumlahan berulang. Misalnya, `'moo' * 3` berarti menggabungkan string 'moo' sebanyak 3 kali. 

### 2. Perbedaan 12 dan '12'
Angka dan digit memiliki perbedaan. `12` merupakan bilangan, sedangkan `'12'` merupakan string yang terdiri dari dua karakter angka.  
Contoh:  
> puts  12  +  12  
> puts '12' + '12'  
> puts '12  +  12'  

Output:  
> 24  
> 1212  
> 12 + 12  
Dari contoh tersebut, angka digunakan untuk operasi matematika, sedangkan string dapat digabungkan atau diulang sebagi teks.

### 3. Problems
Kesalahan dapat terjadi jika mencampurkan angka dan string dalam satu operasi yang tidak sesuai.  
Contoh:  
> puts '12' + 12  
> puts '2' * '5'  

Output:  
> #<TypeError: no implicit conversion of Integer into String>

Kode tersebut menghasilkan pesan kesalahan karena Ruby tidak dapat langsung menjumlahkan string dengan angk aatau menghasilkan string dengan string.  

Contoh lainnya:  
> puts 'Betty' + 12  
> puts 'Fred' * 'John'  

Operasi tersebut juga tidak dapat dilakukan karena tipe datanya tidak sesuai. Selain itu, urutan operasi juga berpengruh. Contohnya, `'pig' * 5` dapat dilakukan karena string diulang sebanyak lima kali. Namun, `5 * 'pig'` tidak dapat dilakukan. 

### 4. Escape Character 
Backslash adalah Escape Character karena digunkan untuk mempertahankan karakter tertentu agar tidak dianggap sebagai penutup string. Backslash juga dapat digunakan unutk menampilkan karakter backslash itu sendiri.  
Contohnya:  
> puts 'You\'re swell!'  
> puts 'backslash at the end of a string:  \\'  
> puts 'up\\down'  
> puts 'up\down'  

Output:  
> You're swell!  
> backslash at the end of a string:  \  
> up\down  
> up\down  

Karena garis miring terbalik tidak lolos daari 'd', tapi memang lolos sendiri, dua string terakhir itu adalah identik. Mereka tidak terlihat sama di kode, tapi di komputer, sebenernya merkea sama. 

## Attribute

| Attribute | Description |
| --- | --- |
| String | Kumpulan karakter |
| Empty String | String tanpa karakter |
| puts | Menampilkan string |
| + | Menggabungkan string |
| * | Mengulang string |
| Integer | Bilangan untuk operasi matematika |
| Escape Character | Mempertahankan atau menampilkan karakter tertentu |
| Apostrof (') | Pembatas string |
| TypeError | Kesalahan akibat operasi tipe data yang tidak sesuai |

## Example


###  code snipet 1 - Menampilkan String
Code: 
```
> puts 'Nama saya adalah Ren.'  
> puts 'Saya mahasiswa Ilmu Perpustakaan.'
```
Output:  
> Nama saya adalah Ren.  
> Saya mahasiswa Ilmu Perpustakaan.

###  code snipet 2 - Menggabungkan String
Code: 
```
> puts 'Saya sedang ' + 'belajar Ruby.'
```
Output:  
> Saya sedang belajar Ruby.

###  code snipet 3 - Mengulang String
Code: 
```
> puts 'Ren ' * 3
```
Output: 
> Ren Ren Ren 

###  code snipet 4 - Perbedaan Angka dan String
Code: 
```
> puts 30 + 10  
> puts '30' + '10'  
```
Output:  
> 40
> 3010

###  code snipet 5 - Menggunakan Escape Character
Code: 
```
> puts 'I\'m studying'
```
Output:  
> I'm studying

## Security and Privacy
Chapter ini membahas penggunaan string dan operasi karakter dalam Ruby, tidak membahas keamanan dan privasi secara khusus. 


## Technical Summary
Chapter ini membahas string sebagai kumpulan karakter dalam Ruby. String dapat ditampilkan menggunakan `puts`, digabungkna dengan operator `+`, dan diulang menggunakan operator `*`. Bab ini juga menjelaskan perbedaan angka dengan string, kesalahan akibat operasi tipe data yang tidak sesuai, serta penggunaan backslash sebagai escape character. 


## Spesifications
- Bahasa pemrograman: Ruby
- Tipe data: String dan Integer
- Perintah output: puts
- Operator penggabungan: +
- Operator pengulangan: *
- Escape character: \
- Penanganan kesalahan: TypeError


## Compability
| Aspect |	Description |
| --- | --- |
| Ruby Syntax	| Materi ini menggunakan sintaks dasar Ruby untuk mengolah string dan angka |
| Data Types and Operators |	Operasi string dapat digunakan dalam program Ruby selama tipe data dan operator yang digunakan sesuai |

## Reference

- Pine, C. (2004). Chapter 2: Letters. In Learn to Program. https://pine.fm/LearnToProgram/chap_02.html
