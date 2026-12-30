---
date: 2026-12-28T09:30:00+07:00
title: Chapter 10 - Block and Procs
group: Ruby
sorts: 10
terms: "programing"
owner: Ardita Indah Pramesti
description: "Membahas penggunaan block dan proc dalam Ruby, termasuk cara membuat, menjalankan, memberikan, dan mengembalikan proc serta mengukur e=waktu eksekusi program." 
---

## General
Block merupakan kumpulan kode yang ditulis di antara `do` dan `end`. Sedangkan `proc` adalah objek yang dapat menyimpan block sehingga kode tersebut bisa dipanggil kapan saja menggunakan metode `call`.

Contoh: 
> toast = Proc.new do  
>   puts 'Cheers!'  
> end  
> 
> toast.call  
> toast.call  
> toast.call  

Output:
> Cheers!  
> Cheers!  
> Cheers!

Block disimpan dalam variabel `toast` menggunakan `Proc.new`. Kemudian, `call` digunakan untuk menjalankan kode di dalamnya sebanyak tiga kali. Block juga dapat menerima parameter. Parameter tersebut ditulis di antara tanda | | dan digunakan untuk menerima nilai yang diberikan ketika proc dipanggil.

Contoh: 
> doYouLike = Proc.new do |aGoodThing|  
>   puts 'I *really* like '+aGoodThing+'!'  
> end  
> 
> doYouLike.call 'chocolate'  
> doYouLike.call 'ruby'  

Output:
> I *really* like chocolate!  
> I *really* like ruby!  

Perbedaan proc dengan metode biasa adalah proc merupakan objek sehingga dapat disimpan dalam variabel, diberikan kepada metode lain, dan dikembalikan oleh metode. 

### 1. Methods Which Take Procs
Proc dapat diberikan sebagai parameter ke dalam suaatu metode. Dengan begitu, metode dapat mengatur kapan dan berapa kali kode dalam proc dijalankan. Contohnya, metode `doSelfImportantly` menjalankan proc setelah menampilkan pesan awal dan sebelum menampilkan pesan akhir. 

Contoh: 
> def doSelfImportantly someProc  
>   puts 'Everybody just HOLD ON!  I have something to do...'  
>   someProc.call  
>   puts 'Ok everyone, I\'m done.  Go on with what you were doing.'  
> end  
> 
> sayHello = Proc.new do  
>   puts 'hello'  
> end  
> 
> sayGoodbye = Proc.new do  
>   puts 'goodbye'  
> end  

> doSelfImportantly sayHello  
> doSelfImportantly sayGoodbye  

Output:
> Everybody just HOLD ON!  I have something to do...  
> hello  
> Ok everyone, I'm done.  Go on with what you were doing.  
> Everybody just HOLD ON!  I have something to do...  
> goodbye  
> Ok everyone, I'm done.  Go on with what you were doing.  

Metode juga dapat menentukan apakah proc dijalankan atau berapa kali proc tersebut dipanggil. Contohnya, `maybeDo` menjalankan proc secara acak, sedangkan `twiceDo` menjalankannya dua kali. 

Contoh: 
> def maybeDo someProc  
>   if rand(2) == 0  
>    someProc.call  
>   end  
> end  
> 
> def twiceDo someProc  
>   someProc.call  
>   someProc.call  
> end  
> 
> wink = Proc.new do  
>   puts '<wink>'  
> end  
> 
> glance = Proc.new do  
>   puts '<glance>'  
> end
>   
> maybeDo wink  
> maybeDo glance  
> twiceDo wink  
> twiceDo glance  

Output:
>        <wink>  
>        <wink>  
>        <glance>  
>        <glance>  

Metode `doUntilFalse` untuk menjalankan proc secara berulang sampai proc mengemablikan nilai `false`. Hasil terakhir yang tidak bernilai `false` akan dikembalikan oleh metode tersebut. 

Contoh: 
> ef doUntilFalse firstInput, someProc  
>   input  = firstInput  
>   output = firstInput  
> 
>   while output  
>     input  = output  
>     output = someProc.call input  
>   end  
> 
>   input  
> end  
> 
> buildArrayOfSquares = Proc.new do |array|  
>   lastNumber = array.last  
>   if lastNumber <= 0  
>     false  
>   else
>     array.pop                         # Take off the last number...  
>     array.push lastNumber*lastNumber  # ...and replace it with its square...  
>     array.push lastNumber-1           # ...followed by the next smaller number.  
>   end  
> end  
> 
> alwaysFalse = Proc.new do |justIgnoreMe|  
>   false  
> end  
> 
> puts doUntilFalse([5], buildArrayOfSquares).inspect  
> puts doUntilFalse('I\'m writing this at 3:00 am; someone knock me out!', alwaysFalse)  

Output:
> [25, 16, 9, 4, 1, 0]   
> I'm writing this at 3:00 am; someone knock me out!  

Metode `inspect` digunakan untuk menampilakn bentuk isi onjek, seperti array, agar lebih mudah dibaca. Contoh ini menunjukkan bahwa satu metode dapat menghasilkan perilaku berbeda bergantung pada proc yang diberikan. 

### 2. Methods Which Return Procs
Proc juga memiliki metode yang dapt membuat dan mengembalikan proc. Contohnya, metode `compose` menerima dua proc, lalu menggabungkannya menjadi metode proc baru. Proc pertama dijalankan terlebih dahulu, lalu hasilnya digunakan oleh proc kedua. 

Contoh: 
> def compose proc1, proc2  
>   Proc.new do |x|  
>     proc2.call(proc1.call(x))  
>   end  
> end  
> 
> squareIt = Proc.new do |x|  
>   x * x  
> end  
> 
> doubleIt = Proc.new do |x|  
>   x + x  
> end  
> 
> doubleThenSquare = compose doubleIt, squareIt  
> squareThenDouble = compose squareIt, doubleIt  
> 
> puts doubleThenSquare.call(5)  
> puts squareThenDouble.call(5)  

Output: 
> 100  
> 50  

`doubleThenSquare` menggandakan angka terlebih dahulu, lalu mengukuadratkannya. Sebaliknya, `squareThenDouble` mengkuadratkan angka terlebih dahulu, lalu menggandakannya. 

### 3. Passing Blocks (Not Procs) into Methods
Ruby memungkinkan untuk memberikan block secara langsung ke dalam metode tanpa harus membuat objek proc terlebih dahulu. Cara ini sering digunakan pada iterator seperti `each` dan `times`. Untuk menerima block sebagai proc di dalam metode, kita menggunakan tanda `&` pada parameter. Contohnya, metode `eachEven` dibuat untuk menjalankan block pada setiap elemen array dengan indeks genap. 

Contoh: 
> class Array  
>   def eachEven(&wasABlock_nowAProc)  
>     # We start with "true" because arrays start with 0, which is even.  
>     isEven = true  
> 
>     self.each do |object|  
>       if isEven  
>         wasABlock_nowAProc.call object  
>       end  
> 
>       isEven = (not isEven)  # Toggle from even to odd, or odd to even.  
>     end  
>   end  
> end  
> 
> ['apple', 'bad apple', 'cherry', 'durian'].eachEven do |fruit|  
>   puts 'Yum!  I just love '+fruit+' pies, don\'t you?'
> end  
> 
>       # Remember, we are getting the even-numbered elements  
>       # of the array, all of which happen to be odd numbers,  
>       # just because I like to cause problems like that.  
> [1, 2, 3, 4, 5].eachEven do |oddBall|  
>   puts oddBall.to_s+' is NOT an even number!'  
> end  

Output:
> Yum!  I just love apple pies, don't you?  
> Yum!  I just love cherry pies, don't you?  
> 1 is NOT an even number!  
> 3 is NOT an even number!  
> 5 is NOT an even number!  

Metode `eachEven` menjalankan block pada elemen dengan indeks genap, yaitu indeks 0, 2, dan 4. Tanda `7` digunakan agar block yang diberikan dapat diterima dan dijalankan sebagai proc. 

### 4. Profiling
Block juga dapat digunakan untuk mengukur waktu yang dibutuhkan suatu bagian program untuk dijalankan. Proses ini disebut *profiling*. Metode `profile` mencatat waktu sebelumnya dan sesudah block dijalankan, kemudian menghitung selisih waktunya. 

Contoh: 
> def profile descriptionOfBlock, &block  
>   startTime = Time.now  
> 
>   block.call  
> 
>   duration = Time.now - startTime  
> 
>   puts descriptionOfBlock+':  '+duration.to_s+' seconds'  
> end  
> 
> profile '25000 doublings' do  
>   number = 1  
> 
>   25000.times do   
>     number = number + number  
>   end  
> 
>       # Show the number of digits in this HUGE number.  
>       puts number.to_s.length.to_s+' digits'  
> end  
> 
> profile 'count to a million' do  
>   number = 0  
> 
>   1000000.times do  
>     number = number + 1  
>   end  
> end  

Output:
> 7526 digits  
> 25000 doublings:  0.026852 seconds  
> count to a million:  0.039258 seconds  

Metode `profile` dapat mengukur waktu berbagai waktu berbagai bagian program tanpa harus menuliskan perintah pengukuran berulang kali. Cukup memasukkan kode yang ingin diukur ke dalam block.

## Attribute
| Attribute | Description |  
| --- | --- |
| Block |	Kumpulan kode yang dijalankan sebagai satu bagian |
| Proc |	Objek yang menyimpan block agar dapat digunakan kembali |
| Proc.new |	Membuat objek proc |
| call |	Menjalankan kode dalam proc |
| Parameter |	Nilai yang diterima oleh block atau proc |
| do...end |	Membatasi kumpulan perintah dalam block |
| \| \|	| Menandai parameter block atau proc |
| &	| Mengubah block menjadi proc agar dapat diterima sebagai parameter metode |
| each |	Menjalankan block pada setiap elemen |
| times |	Mengulang block berdasarkan jumlah tertentu |
| inspect |	Menampilkan representasi objek dalam bentuk teks |
| compose |	Menggabungkan dua proc menjadi proc baru |
| Profiling |	Proses mengukur waktu eksekusi program |
| Time.now |	Mengambil waktu saat ini |

## Example


###  code snipet 1 - Membuat Procs Sederhana
Code: 
```
> greeting = Proc.new do  
>   puts 'Hello, world!'  
> end
>
> greeting.call
```
Output: 
> Hello, world!'

###  code snipet 2 - Proc dengan Parameter
Code: 
```
> sayName = Proc.new do |name|  
>   puts 'My name is ' + name  
> end
> 
> sayName.call 'Ren'
```
Output: 
> My name is Ren

###  code snipet 3 - Mengirim Proc ke Metode
Code: 
```
> def runTask task  
>   puts 'Starting task...'  
>   task.call  
>   puts 'Task completed.'  
> end
> 
> myTask = proc.new do  
>   puts 'Learnig Ruby.'  
> end  
> 
> runTask myTask
```
Output: 
> Starting task...  
> Learnign Ruby.  
> Task complete.

###  code snipet 4 - Menjalankan Block pada Array
Code: 
```
> numbers = [1, 2, 3, 4, 5]  
> 
> number.each do |number|  
>   puts number * 2  
> end 
```
Output: 
> 2  
> 4  
> 6  
> 8  
> 10


###  code snipet 5 - Mengukur Waktu Program 
Code: 
```
> def profile &bloack  
>   startTime = Time.now  
>   block.call  
>   duration = Time.now - startTime  
> 
>   puts 'Execution time: ' + duration.to_s + ' seconds'  
> end  
> 
> profile do  
>   number = 0  
> 
>   1000.time do  
>     number = number + 1  
>   end  
> 
>   puts 'Final number: ' + number.to_s  
> end  
```
Output: 
> Final number: 1000  
> Execution time: 0.000123 seconds

## Security and Privacy
Chapter ini tidak membahas tentang keamanan dan privasi, melainkan berfokus pada penggunaan block dan proc untuk menjalankan serta mengelola kumpulan perintah dalam program Ruby.


## Technical Summary
Chapter 10 membahas block dan proc sebagai cara untuk mengelompokkan serta menjalankan kode secara fleksibel. Proc dapat disimpan dalam variabel, menerima parameter, diberikan kepada metode, dan dikembalikan oleh metode. Block juga dapat diberikan secara langsung menggunakan `&`. Selain iu, block dapat dimanfaatkan untuk melakukan profiling atau mengukur waktu eksekusi program. 


## Spesifications
- Bahasa pemrograman: Ruby
- Konsep: Block dan Proc
- Pembuatan proc: `Proc.new`
- Pemanggilan proc: `call`
- Parameter block: `\|parameter\|`
- Konversi block: Tanda `&`
- Pembatas block: `do...end`
- Iterator: `each`, `times`
- Pengukuran waktu: `Time.now`
- Profiling: Menghitung durasi eksekusi program


## Compability
| Aspect |	Description |
| --- | --- |
| Built-in Features	| Block dan proc merupakan fitur bawaan Ruby yang dapat digunakan tanpa memasang pustaka tambahan |
| Other Features | Keduanya dapat digunakan bersama metode, iterator, array, dan kelas Ruby lainnya |
| Operating System	| Fitur ini dapat digunakan pada sistem operasi yang mendukung Ruby |


## Reference

- Pine, C. (2004). Chapter 10: Blocks and Procs. In Learn to Program. https://pine.fm/LearnToProgram/chap_10.html
