---
date: 2026-12-28
title: Chapter 2 - Letters
group: Ruby
sorts: 2
terms: Ruby, Numbers, Integer, Float, Arithmetic, Mathematical Operations
owner: Ardita Indah Pramesti
description: Membahas string atau kumpulan karakter, operasi penggabungan dan pengulangan string, perbedaan angka dengan string, serta penggunaan escape character dalam Ruby.
---

## General
Dalam pemrograman, kumpulan karakter disebut *string*. String tidak hanya terdiri dari huruf, tetapi juga dapat berisi tanda baca, angka, simbol, dan spasi. String terakhir merupakan *empty string*, yaitu string yang tidak berisi karakter apa pun. Untuk menampilkan string, kita perlu menggunakan perintah [puts].  
Contoh:  
> puts 'Hello, world!'  
> puts ''  
> puts 'Good-bye.'  

Output:  
> Hello, world!
> 
> Good-bye.

### 1. Operasi String
Selain angka, operasi sederhana juga dapat dilakukan pada string. Salah satunya adalah menggabungkan dua string menggunakan operator [+]. 

Contoh:  
> puts 'I like ' + 'apple pie.'  
> puts 'I like' + ' apple pie.'  

Output:  
> I like apple pie.  
> I like apple pie.

Selain digabungkan, string juga dapat diulang menggunkaan operator [*] dengan bilangan.  
Contoh:  
> puts 'blink ' * 4

Output: 
> blink blink blink blink 

Operasi tersebut sama seperti penjumlahan berulang. Misalnya, ['moo' * 3] berarti menggabungkan string 'moo' sebanyak 3 kali. 
