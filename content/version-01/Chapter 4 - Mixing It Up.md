---
date: 2026-12-28
title: Chapter 4 - Mixing It Up
group: Ruby
sorts: 4
terms: Ruby, Conversion, to_s, to_i, to_f, puts, gets, chomp
owner: Ardita Indah Pramesti
description: Membahas cara menggabungkan dan mengolah berbagai jenis data dalam Ruby, termasuk konversi angka dan teks, penggunaan input pengguna, serta penghapusan karakter Enter menggunakan [chomp].
---

## General
### 1. Conversions
Ruby tidak dapat langsung menjumlahkan angka dengan teks karena memiliki jenis data berbeda. Untuk mengatasinya, Ruby menyediakan metode konversi:  
    - to_s : mengubah nilai menjadi teks  
    - to_i : mengubah nilai menjadi bilangan bulat   
    - to_f : mengubah nilai menjadi bilangan desimal. 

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

to_i mengambil angka yang terdapat di awal teks dan mengabaikan bagian yang tidak dikenali. Jika teks diawali huruf, hasil konversinya menjadi 0

### 2. Another Look at puts
puts digunakan untuk menampilkan nilai ke layar. Sebelum menampilkan suatu objek, ruby secara otomatis menggunakan [to_s] untuk mengubahnya menjadi teks.  
Contoh: 
> puts 20  
> puts 20.to_s  
> puts '20'  

Ouput: 
> 20  
> 20  
> 20  

### 3. The methods gets and chomp
gets digunakan untuk menerima masukkan dari pengguna melalui keyboard. Hasilnya selalu berupa teks dan proses inoput berhenti ketika pengguna menekan Enter.   
Contoh: 
> puts gets  
Jika pengguna memasukkan Is there an echo in here?, program akan menampilkan kembali teks tersebut.

Metode gets juga dapat digunakan untuk membuat program interaktif.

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

Namun, gets juga menyimpan karakter Enter di akhir masukkan. Untuk menghapusnya, gunakan metode chomp.  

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
