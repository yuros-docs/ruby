---
date: 2026-12-28T08:30:00+07:00
title: Chapter 0 - Getting Started
group: Ruby 
sorts: 0
terms: Programing
owner: Ardita Indah Pramesti
description: "Pengenalan bahasa pemrograman Ruby, persiapan penggunaan, dan instalasi Ruby pada Windows, Macintosh, dan Linux."
---

## General
### 1. Pengenalan Ruby
Ruby merupakan salah satu bahasa pemrograman yang mudah untuk dipahami dan digunakan, terutama bagi pemula yang ingin belajar pemrograman. Ketika menulis menggunakan bahasa manusia, hasil tulisan disebut sebagai teks, Sementara itu, ketika menulis menggunakan bahasa komputer, hasil tulisannya disebut kode. Kode ditampilkan dengan warna berbeda untuk membedakan,  angka akan ditampilkan dengan warna hijau, bagian yag perlu diketik akan ditampilkan dalam kotak bergaris, sedangkan hasil keluaran program akan ditampilkan dalam kotak warna abu-abu. 

### 2. Instalasi Ruby di Windows
Untuk menggunakan Ruby di Windows, pengguna perlu mengunduh Ruby terlebih dahulu melalui situs resmi. Setelah diunduh, jalankan program instalasi dan ikuti petunjuk yang tersedia. Pengguna dapat menggunakan lokasi instalaasi bawaan jika tidak memiliki kebutuhan khusus. 

Untuk mulai memprogram, pengguna harus mampu menulis program dan untuk menjalankan program. Hal yang diperlukan untuk membuat dan menjalankan program:  
- Teks editor untuk menulis kode program.  
- Command line untuk menjalankan program.   
Salah satu teks editor yang disarankan adalah Sublime Text. Pengguna disarankan untuk membuat folder penyimpanan agar semua program yang sudah dibuat tersimpan dalam satu tempat yang rapi.

Command Prompt dapat dibuka melalui menu Accessories pada Start Menu. Beberapa perintah yang digunakan untuk mengelola folder, yaitu:  
- `cd..` untuk berpindah folder sebelumnya.  
- `cd foldername` untuk masuk ke folder tertentu.  
- `dir /ad` untuk menampilkan daftar folder dalam direktori saat ini.   
Setelah instalasi selesai, Ruby siap digunakan. 

### 3. Instalasi Ruby di Macintosh
Pada Mac OS X versi 10.2 (Jaguar) atau yang lebih baru, Ruby sudah tersedia di dalam sistem. Untuk menulis dan menjalankan program, pengguna memerlukan teks editor dan command line. Command line dapat diakses melalui aplikasi Terminal yang berada di folder Applications/Utilities. Pengguna bebas memilih teks editor yang nyaman digunakan, Sublime Text menjadi salah satu yang direkomendasikan. Jika menggunakan TextEdit, program harus disimpan dalam format teks biasa (*plain text*) agar kode daat dijalankan dengan benar. 

### 4. Instalasi Ruby di Linux
Pengguna perlu memeriksa terlebih dahulu apakah Ruby sudah terinstal dengan perintah [which ruby], jika tertulis seperti `/usr/bin/which: no ruby in (...)`, maka pengguna perlu mengunduh Ruby terlebih dahulu. Untuk mengetahui versi Ruby uang digunakan, jalankan perintah `ruby -v`. Jika versinya sudah lama, pengguna dapat memperbarui. 

Pengguna yang memiliki akses administrator dapat melakukan instalasi Ruby. Jika tidak memiliki akses, pengguna dapat meminta bantuan administrator sistem. Ruby juga dapat dipasang secara mandiri sehingga hanya dapt digunakan oleh akun pengguna sendiri, dengan langkah instalasi sebagai berikut:  
1. Pindahkan file Ruby yang telah diunduh ke direktori sementara, misalnya $HOME/tmp.
2. Ekstrak file menggunakan perintah tar zxvf ruby-1.6.7.tar.gz.
3. Masuk ke direktori hasil ekstraksi dengan perintah cd ruby-1.6.7.
4. Atur konfigurasi instalasi menggunakan ./configure --prefix=$HOME.
5. Bangun Ruby Interpreter dengan perintah make.
6. Pasang Ruby menggunakan perintah make install.
7. Tambahkan direktori $HOME/bin ke command search path melalui pengaturan file $HOME/.bashrc.
8. Keluar dan masuk kembali ke sistem agar perubahan diterapkan.  
Setelah selesai, periksa kembali instalasi dengan perintah `ruby -v`. Jika versi Ruby berhasil ditampilkan, berarti instalasi telah berhasil dan Ruby siap digunakan. 

## Attribute

| Attribute | Description |  
| --- | --- |
| Programming Language | Ruby |
| Interpreter | Ruby Interpreter |
| Text Editor | Sublime Text dan TextEdit |
| Command Line | Command Prompt dan Terminal |
| Operating System | Windows, Macintosh, dan Linux |
| File Format | Plain Text |
| Installation | Melalui installer atau terminal |
| File Extension | .rb |

## Example


###  code snipet 1 - Menampilkan Teks
Code: 
```
> puts "Hello, World!"
```
Output: 
> Hello, World!

###  code snipet 2 - Menampilkan Nama
Code: 
```
> puts "My name is Ren"
```
Output: 
> My name is Ren

###  code snipet 3 - Menampilkan Informasi 
Code: 
```
> puts "I am learning Ruby"  
> puts "Ruby is easy to learn"
```
Output:
> I am learning Ruby   
> Ruby is easy to learn

###  code snipet 4 - Menjalankan Operasi Matematika
Code: 
```
> puts 20 + 5
```
Output: 
> 25

###  code snipet 5 - Menampilkan Beberapa Informasi
Code: 
```
> puts "Programming Language: Ruby"  
> puts "Material: Getting Started"  
> puts "Status: Mulai Belajar"  
```
Output: 
> Programming Language: Ruby  
> Material: Getting Started  
> Status: Mulai Belajar 


## Security and Privacy
Chapter ini membahas materi tentang pengenalan bahasa pemrograman Ruby dan proses instalasinya, tidak membahas keamanan dan privasi secara khusus.  

## Technical Summary
Ruby membutuhkan interpreter untuk menjalankan kode program, teks editor untuk menulis kode dan command line untuk mengeksekusinya. Ruby dapat dipasang dan digunakan di Windows, Macintosh, maupun Linux dengan prosedur instalasi yang berbeda. 


## Spesifications

- Bahasa pemrograman: Ruby
- Teks editor: Sublime Text atau TextEdit
- Command line: Command Prompt atau Terminal
- Format penyimpanan teks: Plain Text
- Linux menggunakan perintah `configure`, `make`, dan `make install` untuk proses instlasi mandiri 

## Compability

| Aspect | Description |
| --- | --- |
| Windows |	Ruby dapat dijalankan menggunakan Command Prompt |
| Macintosh (macOS) |	Ruby dapat dijalankan menggunakan Terminal |
| Linux	| Ruby dapat dijalankan menggunakan Terminal |

## Reference

- Pine, C. (2004). Chapter 0: Getting Started. In Learn to Program. https://pine.fm/LearnToProgram/chap_00.html
