---
date: 2026-12-28T09:20:00+07:00
title: Chapter 9 - Classes
group: Ruby
sorts: 9
terms: "programing"
owner: Ardita Indah Pramesti
description: "Membahas kelas dan objek dalam Ruby, termasuk penggunaan kelas bawaan, pembuatan kelas sendiri, penambahan metode, serta penggunaan variabel instans." 
---

## General
Bab ini mempelajari class dalam Ruby. Jenis objek seperti teks (string), bilangan bulat (integer), bilangan desimal (float), dan array (Array). Setiap jenis objek tersebut termasuk ke dalam kelas tertentu. Nama kelas dalam Rubuy selalu diawalli dengan huruf kapital. Untuk membuat objek baru dari satu kelas, kita dapat menggunakan metode `new`. 

Contoh: 
> a = Array.new  + [12345]  # Array  addition.  
> b = String.new + 'hello'  # String addition.  
> c = Time.new  
>  
> puts 'a = '+a.to_s  
> puts 'b = '+b.to_s  
> puts 'c = '+c.to_s  

Output: 
> a = [12345]  
> b = hello  
> c = 2021-02-26 13:39:11 -0800  

Array dan teks biasanya dibuat menggunakan tanda [] dan tanda petik, sehingga tidak perlu menggunakan `new`. Namun, `Array.new` dapat digunakan untuk membuat array kosong, sedangkan `String.new` digunakan untuk membuat teks kososng. Bilangan merupakan pengecualian karena objek angka tidak dapat dibuat menggunakan `Interger.new`. 

### 1. The Time Class
Kelas `Time` digunakan untuk merepresentasikan waktu atau momen tertentu. Kita dapat menambahkan atau mengurangi angka pada objek waktu untuk mendapatkan waktu yang berbeda. Misalnya, menambahkan angka `60` berarti menambahkan waktu sebanyak 60 detik. 

Contoh: 
> time  = Time.new   # The moment I generated this web page.  
> time2 = time + 60  # One minute later.  
> 
> puts time  
> puts time2  

Output: 
> 2021-02-26 13:39:11 -0800  
> 2021-02-26 13:40:11 -0800

Jika ingin menentukan tanggal dan waktu tertentu dapat menggunakan `Time.mktime`. Parameter dimasukkan berupa tahun, bulan, tanggal, jam, dan menit. Semakin banyak parameter yang ditambahkan, semakin spesifik waktu yang dihasilkan. 

Contoh: 
> puts Time.mktime(2000, 1, 1)          # Y2K.  
> puts Time.mktime(1976, 8, 3, 10, 11)  # When I was born.

Output:
> 2000-01-01 00:00:00 -0800  
> 1976-08-03 10:11:00 -0700

### 2. The Hash Class
Hash memiliki fungsi yang mirip dengan array, yaitu menyimpan beberapa objek. Jika array menggunakan nomor indeks ang dimulai dari 0, sedangkan hash menggunakan *key* atau kunci untuk mengakses nilai. Kunci tersebut dapat berupa berbagai jenis objek, tapi biasanya menggunakan teks. Hash cocok digunakan untuk menyimpan data yang memiliki nama atau kategori tertentu dan tidak harus disusun berdasarkan urutan. 

Contoh: 
> colorArray = []  # same as Array.new  
> colorHash  = {}  # same as Hash.new  
>
> colorArray[0]         = 'red'  
> colorArray[1]         = 'green'  
> colorArray[2]         = 'blue'  
> colorHash['strings']  = 'red'  
> colorHash['numbers']  = 'green'  
> colorHash['keywords'] = 'blue'  
>   
> colorArray.each do |color|  
>   puts color  
> end  
> colorHash.each do |codeType, color|  
>   puts codeType + ':  ' + color  
> end  

Output: 
> red  
> green  
> blue  
> strings:  red  
> numbers:  green  
> keywords:  blue 

Nomor indeks digunakan untuk mengetahui data yang disimpan, hash menggunakan kunci yang menjelaskan isi datanys, sehingga lebih mudah dikenali. Array digunakan ketika urutan data penting, sedangkan hash digunakan ketika data lebih mudah dikelompokkan berdasarkan kunci. Hash juga dapat menggunakan objek lain sebagai kunci, seperti angka, array, bahkan objek `Time`. 

Contoh: 
> weirdHash = Hash.new  
>
> weirdHash[12] = 'monkeys'  
> weirdHash[[]] = 'emptiness'  
> weirdHash[Time.new] = 'no time like the present'  

Pemilihan antara array dan hash bergantung pada kebutuhan program. 

### 3. Extending Classes
Ruby dapat menambahkan metode baru ke dalam kelas yang sudah tersedia. Jika menambahkan metode `to_eng` ke kelas `Integer` agar angka dapat diubah menjadi tulisan dalam bahasa Inggris, cukup menuliskan `22.to_eng` daripada memanggil ,etode `englishNumber 22`.

Contoh: 
> class Integer  
>   def to_eng  
>     if self == 5  
>       english = 'five'  
>     else  
>       english = 'fifty-eight'  
>     end  
> 
>     english  
>   end  
> end  
> 
>     # I'd better test on a couple of numbers...        
> puts 5.to_eng  
> puts 58.to_eng  

Output: 
> five  
> fifty-eight  

`classs Integer` digunakan untuk membuka kelas `Integer` dan menambahkan metode baru bernama `to_eng`. Kata `self` digunakan untuk merujuk pada objek yang sedang menjalankan metode, yaitu angka yang dipanggil. Setelah metode ditambahkan, semua objek bilangan bulat dapat menggunakan metode tersebut. 

### 4. Creating Classes
Setiap kelas dapat memiliki metode yang menentukan tindakan objek. `Die` digunakan untuk membuat objek dadu dengan metode `roll` yang menghasilkan angka acak dari 1 sampai 6.

Contoh:
> class Die  
> 
>   def roll  
>     1 + rand(6)  
>   end  
> 
> end  
> 
>     # Let's make a couple of dice...  
> dice = [Die.new, Die.new]  
> 
>     # ...and roll them.  
> dice.each do |die|  
>   puts die.roll  
> end  

Output: 
> 6  
> 2

Setiap kali melempar dadu, program akan memberikan jawaban yang berbeda. Jika ingin mempertahankan angka tersebut harus membuat variabel untuk menunjuk ke angka tersebut. Namun, jika mencoba untuk menyimpan angka yang dilempar ke (lokal) Variabel dalam lemparan, akan hilang segera setelah lemparan selesai, sehingga kita perlu menyimpan nomornya di variabel jenis berbeda. 

### 5. Instance Variables
Variabel instans adalah variabel yang menyimpan data milik suatu objek. Variabel ini ditandai dengan simbol `@` dan nilaninya tetap tersimpan selama obejk masih digunakan. Pada contoh dadu, `@numberShowing` digunakan untuk menyimpan angka yang muncul. Metode `roll` mengacak angka, sedangkan `showing` menampilkan angka yang tersimpan. 

Contoh: 
> class Die  
> 
>   def roll  
>     @numberShowing = 1 + rand(6)  
>   end  
> 
>   def showing  
>     @numberShowing  
>   end  
> 
> end  
> 
> die = Die.new  
> die.roll  
> puts die.showing  
> puts die.showing  
> die.roll  
> puts die.showing  
> puts die.showing  
 
Output: 
> 4  
> 4  
> 6  
> 6  

Untuk menentukan kondisi awal objek, Ruby menyediakan metode `intialize`. Metode ini dijalankan secara otomaris ketika objek dibuat. 

Contoh: 
> class Die
> 
>       def initialize  
>           # I'll just roll the die, though we  
>           # could do something else if we wanted  
>           # to, like setting the die with 6 showing.  
>           roll  
>       end  
> 
>       def roll  
>          @numberShowing = 1 + rand(6)  
>       end  
>   
>          def showing  
>          @numberShowing  
>       end  
> 
> end
> 
> puts Die.new.showing

Output: 
> 1

Metode `roll` langsung dipanggil agar dadu memiliki angka sejak awal. 

## Attribute
| Attribute | Description |  
| --- | --- |
| Class |	Cetak biru untuk membuat objek |
| Object |	Hasil atau instans dari suatu kelas |
| new |	Membuat objek baru dari suatu kelas |
| Time |	Kelas untuk merepresentasikan waktu | 
| Time.mktime |	Membuat objek waktu berdasarkan tanggal dan waktu tertentu |
| Hash |	Struktur data yang menyimpan pasangan kunci dan nilai |
| Array |	Struktur data yang menyimpan kumpulan objek berdasarkan indeks |
| Integer |	Kelas untuk bilangan bulat |
| String	| Kelas untuk teks |
| self |	Merujuk pada objek yang sedang menjalankan metode |
| class |	Mendefinisikan atau membuka suatu kelas |
| initialize |	Metode yang dijalankan otomatis ketika objek dibuat |
| Instance Variable |	Variabel milik objek yang ditandai dengan @ |
| rand |	Menghasilkan angka secara acak |
| private |	Membatasi akses metode agar tidak dipanggil langsung dari luar objek |

## Example


###  code snipet 1 - Membuat Kelas Sederhana
Code: 
```
> class Student  
>   def introduce  
>       puts 'Hello, my name is Ren.'  
>   end  
> end  
>
> student = Student.new  
> student.introduce
```
Outout: 
> Hello, my name is Ren.

###  code snipet 2 - Membuat Metode dengan Parameter
Code:
```
> class Greeting  
>   def sayHello name  
>       puts 'Hello, ' + name + '!'  
>   end  
> end
> 
> greeting = Greeting.new  
> greeting.sayHello 'Ren'
```
Output: 
> Hello, Ren!

###  code snipet 3 - Menggunakan Instance Varible
Code: 
```
> class Cat  
>   def setName name  
>       @name = name  
>   end
> 
>   def showName  
>       puts @name  
>   end  
> end
> 
> cat = Cat.new  
> cat.setName 'Xiao'  
> cat.showName
```
Output: 
> Xiao


###  code snipet 4 - Menggunakan Initialize
Code: 
```
> class Book  
>   def initialize title  
>       @title = title  
> end
> 
>   def showTitle  
>       puts @title  
>   end  
> end
> 
> book = Book.new 'Ruby Programming'  
> book.showTitle
```
Output: 
> Ruby Programming


###  code snipet 5 - Menggunakan Metode Private
Code: 
```
> class Calculator  
>   def calculate  
>       puts add  
>   end
>
>   def add  
>       20 + 5  
>   end  
> end
> 
> calculator = Calculator.new  
> calculator.calculate
```
Output: 
> 25

## Security and Privacy
Terdapat konsep `private` yang dapat membatasi akses terhadap metode tertentu dalam suatu kelas. 


## Technical Summary
Chapter 9 membahas konsep kelas dan objek dalam Ruby. Materi mencakup penggunaan kelas bawaan seperti `Time`, `Hash`, dan `Array`, penambahan metode pada kelas yang sudah tersedia, serta pembuatan kelas sendiri. Selain itu, terdapat pembahasan mengenai penggunaan variabel instansi untuk menyimpan data ibjek dan etode `initialize` untuk menentukan kondisi awal subjek. 


## Spesifications
- Bahasa pemrograman: Ruby
- Konsep pemrograman: Object-Oriented Programming (OOP)
- Struktur data: Array dan Hash
- Kelas bawaan: `String`, `Integer`, `Float`, `Array`, `Hash`, `Time`
- Definisi kelas: `class...end`
- Pembuatan objek: `new`
- Metode inisialisasi: `initialize`
- Varianel instans: Diawali simbol @
- Referensi objek: `self`
- Metode akses terbatas: `private`


## Compability
| Aspect |	Description |
| --- | --- |
| Built-in Features |	Kelas merupakan fitur bawaan Ruby yang dapat digunakan tanpa pustaka tambahan |
| Operating System |	Kelas dapat digunakan pada berbagai sistem operasi yang mendukung Ruby, seperti Windows, macOS, dan Linux |
| Other Features	| Kelas dapat digunakan bersama fitur Ruby lainnya, seperti array, hash, metode, dan variabel |


## Reference

- Pine, C. (2004). Chapter 9: Classes. In Learn to Program. https://pine.fm/LearnToProgram/chap_09.html
