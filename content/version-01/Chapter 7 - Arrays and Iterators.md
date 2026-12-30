---
date: 2026-12-30T13:48:20+07:00
title: Chapter 7 - Arrays and Iterators
group: Ruby
sorts: 7
terms: "programing"
owner: Ardita Indah Pramesti
description: "Membahas penggunaan array untuk menyimpan beberapa objek dalam satu variabel serta metode untuk mengakses, menampilkan, dan mengolah elemen array."
---


## General
### 1. Arrays
Array adalah daftar yang digunakan untuk menyimpan beberapa objek dalam sastu variebel. Setiap elemen dalam array memiliki nomor indeks yang dimulai dari angka 0.

Code: 
> names = ['Ada', 'Belle', 'Chris']  
>   
> puts names  
> puts names[0]  
> puts names[1]  
> puts names[2]  
> puts names[3]

Output: 
> Ada  
> Belle  
> Chris  
> Ada  
> Belle  
> Chris

`puts names` menampilkan seluruh isi array.`names [0]`, `names [1]`, dan `names [2]` digunakan untuk mengambil data berdasarkan indeks. Jika indeks yang diminta tidak tersedia, Ruby akan menghasilkan `nil`, yaitu nilai yang menunjukkan tidak adanya objek. Contohnya `names [3]` menghasilkan `nil` karena array tersebut hanya memiliki indeks [0, 1, dan 2]. 

### 2. The Method Each
Digunakan untuk menjalankan perintah pada setiap objek dalam array tanpa harus memanggil indeks satu per satu. 

Contoh: 
> languages = ['English', 'German', 'Ruby']  
> 
> languages.each do |lang|  
>   puts 'I love ' + lang + '!'  
>   puts 'Don\'t you?'  
> end  
> 
> puts 'And let\'s hear it for C++!'  
> puts '...'  

Output:
> I love English!  
> Don't you?  
> I love German!  
> Don't you?  
> I love Ruby!  
> Don't you?  
> And let's hear it for C++!  
> ...

Metode `each` disebut *iterator* karena menjalankan perintah secara berulang pada setiap elemen. Selain `each`, juga terdapat metode `times` yang digunakan untuk mengulang perintah berdasarkan jumlah tertentu yang menggunakan blok `do...end`. 

Contoh: 
> 3.times do  
>   puts 'Hip-Hip-Hooray!'  
> end

Output:
> Hip-Hip-Hooray!  
> Hip-Hip-Hooray!  
> Hip-Hip-Hooray!

### 3. More Array Method
Ruby memiliki berbagai metode untuk mengolah array. Beberapa metode bekerja seperti metode pada teks, tapi digunakan untuk mengolah elemen dalam array. 

a. Metode `to_s` dan `join`  
Contoh: 
> foods = ['artichoke', 'brioche', 'caramel']  
>   
> puts foods  
> puts  
> puts foods.to_s  
> puts  
> puts foods.join(', ')  
> puts  
> puts foods.join('  :)  ') + '  8)'  
>   
> 200.times do  
>   puts []  
> end   

Output:
> artichoke  
> brioche  
> caramel  
>   
> ["artichoke", "brioche", "caramel"]  
>   
> artichoke, brioche, caramel  
>   
> artichoke  :)  brioche  :)  caramel  8)  

`puts` menampilkan setiap elemen array pada abris berbeda. Ketika array kosong ditampilkan, tidak ada isi yang dicetak. 

b. Metode `push`, `pop`, dan `last`  
Contoh: 
> favorites = []  
> favorites.push 'raindrops on roses'  
> favorites.push 'whiskey on kittens'  
>   
> puts favorites[0]  
> puts favorites.last  
> puts favorites.length  
>   
> puts favorites.pop  
> puts favorites  
> puts favorites.length  

Output:
> raindrops on roses  
> whiskey on kittens  
> 2  
> whiskey on kittens  
> raindrops on roses  
> 1

`push` menambahkan dua elemen. Kemudian, `pop` mengambil dan menghapus elemen terakhir sehingga jumlah elemen array berkurang satu. 


## Attribute
| Attribute | Description |  
| --- | --- |
| Array |	Menyimpan beberapa objek dalam satu variabel |
| Element |	Objek atau data yang terdapat dalam array |
| Index |	Nomor posisi elemen yang dimulai dari 0 |
| each |	Menjalankan perintah pada setiap elemen array |
| times |	Mengulang perintah berdasarkan jumlah tertentu |
| to_s |	Mengubah array menjadi string |
| join |	Menggabungkan elemen array menjadi satu teks |
| push |	Menambahkan elemen ke dalam array |
| pop |	Mengambil dan menghapus elemen terakhir |
| last |	Mengambil elemen terakhir tanpa menghapusnya |
| length |	Menghitung jumlah elemen dalam array |
| nil |	Nilai yang menunjukkan tidak adanya objek |
| do...end |	Membatasi blok perintah yang dijalankan |

## Example


###  code snipet 1 - Membuat dan Menampilkan Array
Code:
```
> animals = ['cat', 'fox', 'rabbit']  
> 
> puts animals
```
Output: 
> Cat  
> Fox  
> Rabbit

###  code snipet 2 - Mengambil Elemen Berdasarkan Indeks
Code: 
```
> names = ['Ren', 'Juan', 'Jun']
> 
> puts names[0]  
> puts names[2]
```
Output: 
> Ren  
> Jun

###  code snipet 3 - Menggunakan Each
Code: 
```
> numbers = [1,2,3,4,5]
> 
> numbers.each do |number|  
>       puts number 2  
> end
```
Output: 
> 2  
> 4  
> 6  
> 8  
> 10 

###  code snipet 4 - Menggabubngkan Array dengan `join`
Code: 
```
> hobbies = ['reading', 'singing', 'writing'] 
> 
> puts hobbies.join(',')
```
Output: 
> reading, singing, writing

###  code snipet 5 - Menambahkan dan Menghapus Elemen
Code: 
```
> flowers = ['rose', 'sunflower']
> 
> flowers.push 'lily'  
> puts flowers
> 
> flowers.pop  
> puts flowers
```
Output: 
> rose  
> sunflower  
> lily  
> rose  
> sunflower

## Security and Privacy
Chapter ini tidak membahas tentang keamanan dan privasi, melainkan berfokus pada penggunaan array dan iterator untuk mengelola data dalam program Ruby.  



## Technical Summary
Chapter 7 membahas array sebagai struktur data untuk menyimpan beberapa objek dalam satu variabel. Setiap elemen dapat diakses menggunakan indeks yang dimulai dari 0. Ruby menyediakan metode `each` dan `times` untuk melakukan pengulangan, serta `to_`, `join`, `push`, `pop`, `last`, dan `length` untuk mengolah elemen array. 


## Spesifications
- Bahasa pemrograman: Ruby
- Struktur data: Array
- Indeks: Dimulai dari 0
- Nilai kosong: `nil`
- Iterator: `each`, `times`
- Metode array: `to_`, `join`, `push`, `pop`, `last`, `length`
- Blok perintah: `do...end`


## Compability
| Aspect | Description |
| --- | --- |
| Built-in Features | Array dan Iterator merupakan fitur bawaan Ruby yang dapat digunakan tanpa memasang pustaka tambahan |
| Operating System | Fitur ini dapat digunakan pada berbagai sistem operasi yang mendukung Ruby, seperti Windows, masOc, dan Linux |


## Reference

- Pine, C. (2004). Chapter 7: Arrays and Iterators. In Learn to Program. https://pine.fm/LearnToProgram/chap_07.html
