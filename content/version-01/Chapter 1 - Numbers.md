---
date: 2026-12-28T08:40:00+07:00
title: Chapter 1 - Numbers
group: Ruby
sorts: 1
terms: "programing"
owner: Ardita Indah Pramesti
description: "Membahas penggunaan angka dalam Ruby, jenis angka integer dan float, operatimatika, serta penggunaan tanda kurung dalam perhitungan."
---

## General
Selesai persiapan selesai, program Ruby dapat mulai dibuat menggunakan text editor. Contoh kode pertama adalah:
> puts 1 + 2  

Program disimpan dengan nama [calc.rb], kemudian jalankan melalui command line menggunakan perintah [ruby calc.rb]. Hasilnya adalah angka 3.  
Perintah [puts] digunakan untuk menampilkan hasil atau nilai ke layar.

### 1. Integer dan Float
- Integer adalah angka tanpa tanda desimal, seperti:
> 5  
> -205  
> 0  

- Float adalah angka yang memiliki tanda desimal, seperti:
> 54.321  
> 0.001  
> 0.0

Integer biasanya digunakan dalam perhitungan sehari-hari, sedangkan float lebih sering digunakan untuk perhitungan ilmiah, eksperimen fisika, dan grafik tiga dimensi. 

### 2. Operasi Aritmatika Sederhana
Ruby dapat digunakan untuk melakukan perhitungan matematika seperti kalkulator. Operator yang digunakan adalah + untuk penjumlahan, - untuk pengurangan, * untuk perkalian, dan / untuk pembagian.  
Contoh penggunaan operasi aritmatika dengan float.  
> puts 1.0 + 2.0  
> puts 2.0 * 3.0  
> puts 5.0 - 8.0  
> puts 9.0 / 2.0  

Output yang dihasilkan:  
> 3.0  
> 6.0  
> -3.0  
> 4.5  

Spasi dalam kode tidak memengaruhi hasil, tetapi dapat membuat program lebih mudah dibaca.  

Jika operasi yang sama dilakukan menggunakan integer:  
> puts 1+2  
> puts 2*3  
> puts 5-8  
> puts 9/2  

Output yang dihasilkan:  
> 3  
> 6  
> -3  
> 4  

Perbedaan terlihat pada pembagian 9/2. Jika menggunakan integer, hasilnya adalah 4, bukan 4.5, karena pembagian integer menghasilkan bilangan bulat dengan membuang bagian desimal. Pembagian integer berguna dalam situasi yang tidak dapat dibagi menjadi bagian pecahan. Contohnya, jika memilki uang 9 dolar dan harga satu tiket bioskop 2 dolar, maka jumlah tiket yang dapat dibeli adalah 4 tiket. 

### 3. Penggunaan Tanda Kurung  
Untuk membuat operasi matematika yang lebih kompleks, Ruby menyediakan tanda kurung () untuk menentukan perhitungan.  
Contoh:  
> puts 5 * (12-8) + -15  
> puts 98 + (59872 / (13*8)) * -52

Output yang dihasilkan:  
> 5  
> -29802

Tanda kurung membantu mengatur bagian operasi yang harus dihitung terlebih dahulu.  

## Attribute
| Attribute | Description |
| --- | --- |
| Data Type | Integer dan Float |
| Integer | Angka tanpa desimal |
| Float | Angka dengan desimal | 
| Addition | Operator + |
| Subtraction | Operator - |
| Multiplication | Operator * |
| Division | Operator / |
| Parentheses | Tanda Kurung () |
| Output Command | puts |
| File Extension | .rb |

## Example

###  code snipet 1 - Operasi Penjumlahan
Code:  
```
> puts 15 + 10  
```
Output:
> 25

###  code snipet 2 - Operasi Pengurangan
Code:
```
> puts 50 - 30  
```
Output:
> 20

###  code snipet 3 - Operasi Perkalian 
Code:  
```
> puts 5 * 5 
```
Output:
> 25

###  code snipet 4 - Operasi Pembagian
Code:
```
> puts 100 / 2  
```
Output:
> 50

###  code snipet 5 - Penggunaan Tanda Kurung
Code:
```
> puts (10 + 5) * 2 
```
Output:
> 30

## Security and Privacy
Chapter ini membahas materi tentang penggunaan angka dan operasi matematik dalam Ruby, tidak membahas keamanan dan privasi secara khusus.  


## Technical Summary
Ruby mendukung dua jenis angka, yaitu Integer dan Float. Keduanya dapat digunakan untuk melakukan operasi aaritmatika seperti penjumlahan, pengurangan, perkalian, dan pembagian. Tanda kurung juga dapat digunakan untuk mengatur urutan perhitungan. 


## Spesifications
- Bahasa pemrograman: Ruby
- Tipe data angka: Integer dan Float
- Operator aritmatika: `+`, `-`, `*`, `/`
- Perintah output: `puts`
- Ekstensi file: `.rb`


## Compability
| Aspect | Description |
| --- | --- |
| Ruby syntax | Materi penggabungan sintaks dasar bahasa pemrograman Ruby |
| Data type and operation | Operasi angka dana aritmatika dapat digunakan pada lingkungan Ruby yang mendukung tipe data `Integer` dan `Float` |


## Reference

- Pine, C. (2004). Chapter 1: Numbers. In Learn to Program. https://pine.fm/LearnToProgram/chap_01.html
