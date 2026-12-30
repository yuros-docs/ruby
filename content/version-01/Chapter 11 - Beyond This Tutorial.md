---
date: 2026-12-28T09:40:00+07:00
title: Chapter 11 - Beyond This Tutorial
group: Ruby
sorts: 12
terms: "programing"
owner: Ardita Indah Pramesti
description: "Membahas fitur dan sumber belajar lanjutan Ruby, seperti IRB, Ruby-Talk, prinsip TMTOWTDI, serta penggunaan if, unless, while, dan yield dalam program."
---

## General
### 1. IRB: Interactive Ruby
IRB merupakan fitur Ruby yang memungkinkan kita mencoba perintah Ruby secara langsung melalui command prompt. Kita dapat mengentikkan ekspresi Ruby dan langsung melihat hasilnya tanpa harus membuat file program terlebih dahulu. Untuk menggunakan, ketik `irb` pada command prompt. Hasilnya akan langsung ditampilkan. 

Contoh: 
> 1 + 2  

Output: 
> 3

Untuk keluar dari IRB, ketik `exit`.

### 2. The Pickaxe: "Programming Ruby"
Buku *Programming Ruby, The Pragmatic Programmer's Guide yang ditulis oleh David Thomas dan Andrew Hunt merupakan salah satu sumber belajar Ruby yang direkomendasikan. Buku ini membahas berbagai materi Ruby, mulai dari dasar hingga tingkat lanjut. Di dalamnya juga terdapat penjelasan dan contoh penggunaan berbagai method pada setiap class. Salah satu tempat untuk menemukan dokumentasinya adalah `Ruby-Doc.org`.

### 3. Ruby-Talk: the Ruby Mailing List
Ruby-Talk merupakan milis atau komunitas diskusi bagi pengguna Ruby. Tempat ini dapat digunakan ketika kita mengalami kesulitan memahami suatu materi atau ingin mengetahui apakah orang lain pernah membuat program dengan fungsi yang sama. Anggotanya dapat saling bertukar informasi, memberikan saran, dan membantu menyelesasikan maslaah pemrograman. Diskusi Ruby-Talk juga bersedia melalui newsgroup `comp.lang.ruby`. 

### 4. Tim Toady (TMTOWTDI)
TMTOWTDI merupakan singkatan dari There's More Than One Way To Do It, yang berarti ada lebih dari satu cara untuk melakukan sesuatu dalam pemrograman. Ruby menyediakan beberapa cara untuk menulis kode dengan fungsi yang sama. Contohnya, selain menggunakan tanda petik tunggal, string juga dapat dibuat dengan cara lain. Begitu pula dengan percabangan `if`, Ruby memiliki bentuk lain yaitu `unless`. Ruby juga menyediakan bentuk penulisan singkat untuk `if`, `unless`, dan `while`. 

Contoh: 
>       # These words are from a program I wrote to generate  
>       # English-like babble.  Cool, huh?  
> puts 'grobably combergearl thememberate' if 5 == 2 ** 2 + 1 ** 1  
> puts 'enlestrationshifter supposine' unless 'Chris'.length == 5  

Output: 
> grobably combergearl thememberate

Perintah `puts` dapat ditulis dalam satu baris bersama kondisi `if` atau `unless`. 

Selain menggunakan `&block` dan `block.call`, Ruby memiliki cara lain untuk menjalankan block, yaitu menggunakan `yield`. 

Contoh menggunakan `&block`:
>  def doItTwice(&block)  
>   block.call  
>   block.call  
> end  
> 
> doItTwice do  
>   puts 'murditivent flavitemphan siresent litics'  
> end  

Output: 
> murditivent flavitemphan siresent litics  
> murditivent flavitemphan siresent litics  

Contoh menggunakan `yield`: 
> def doItTwice  
>   yield  
>   yield  
> end  
> 
> doItTwice do  
>   puts 'buritiate mustripe lablic acticise'  
> end  

Output:
> buritiate mustripe lablic acticise  
> buritiate mustripe lablic acticise  

Keduanya memiliki fungsi yang sama, yaitu menjalankan block sebanyak dua kali. Perbedaannya, `yield` dapat langsung digunakan tanpa mengubah block menjadi proc terlebih dahulu. 

## Attribute
| Attribute | Description |  
| --- | --- |
| IRB |	Menjalankan perintah Ruby secara langsung |
| Programming Ruby |	Buku referensi untuk mempelajari Ruby |
| Ruby-Talk	| Komunitas diskusi pengguna Ruby |
| TMTOWTDI |	Prinsip bahwa terdapat beberapa cara untuk menyelesaikan suatu hal |
| if |	Menjalankan perintah ketika kondisi bernilai benar |
| unless |	Menjalankan perintah ketika kondisi bernilai salah |
| yield	| Menjalankan block yang diberikan saat method dipanggil |
| while	| Menjalankan perintah selama kondisi bernilai benar |

## Example


###  code snipet 1 - Menggunakan IRB 
Code: 
```
> puts 23 + 13  
> puts 23 - 7  
> puts 8 * 9
```
Output: 
> 36  
> 16  
> 72

###  code snipet 2 - Menggunakan `if` satu baris
Code: 
```
> age = 20  
> puts 'You are an adult.' if age >= 18
```
Output: 
> You are an adult. 

###  code snipet 3 - Menggunakan `unless` satu baris
Code: 
```
> temperature = 25  
> puts 'It is not cold.' unless temperature < 15
```
Output: 
> It is not cold. 

###  code snipet 4 - Menggunakan `yield`
Code: 
```
> def sayHello  
>       yield  
> end  
>
> sayHello do  
>       puts 'Hello, Ren!'  
> end
```
Output: 
> Hello, Ren!

###  code snipet 5 - Menggunakan `while`
Code: 
```
> number = 1  
> 
> while number <= 5  
>       puts number  
>       number = number + 1  
> end
```
Output: 
> 1  
> 2  
> 3  
> 4  
> 5

## Security and Privacy
Chapter ini tidak membahas tentang keamanan dan privasi, melainkan berfokus pada penggunaan fitur ruby, sumber belajar, dan komunitas diskusi.  




## Technical Summary
Bab 11 ini memperkenalkan beberapa fitur dan sumber belajar lanjutan dalam Ruby, seperti IRB untuk mencoba kode secara langsung, Ruby-Talk untuk berdiskusi, sserta prinsip TMTOWTDI yang menunjukkan bahwa suatu perintah dapat ditulis dengan beberapa caara. Selain itu, dipelajari penggunaan `if`, `unless`, dan `yield` sebagai alternatif dalam penulisan program. 


## Spesifications
- Bahasa pemrograman: Ruby
- Interactive tool: IRB (Interactive Ruby)
- Percabangan: `if`, `unless`
- Perulangan: `while`
- Block: `&block`, `block.call`, `yield`
- Prinsip penulisan: TMTOWTDI
- Sumber dokumentasi: Programming Ruby dan Ruby-Doc.org


## Compability
| Aspect |	Description |
| --- | --- |
| Ruby Features	| Fitur dan sintaks yang dibahas merupakan bagian dari bahasa pemrograman Ruby |
| Operating System	| IRB dapat digunakan melalui lingkungan yang mendukung Ruby, seperti Windows, macOS, dan Linux |


## Reference

- Pine, C. (2004). Chapter 11: Beyond This Tutorial. In Learn to Program. https://pine.fm/LearnToProgram/chap_11.html
