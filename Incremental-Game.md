Technical Design Document
 [Incremental Game]





















 
Content version history

Time	Ver	Author	Changes/improvement
04-10-2021	0.1	Dwi 	Penambahan Save and Load Progress Local
04-10-2021	0.2	Dwi 	Konfigurasi Google analytics dan Register Android App
04-10-2021	0.3	Dwi	Penambahan Save and Load Progress Cloud


 
Table of Content
Template Version history1
Content version history2
Table of Content3
1Introduction4
2Technical Overview4
2.1Target System Requirements4
2.2Tools Used4
2.3Engines & Middleware5
2.4File Format5
2.5Technical Code5
3Technical Feature5
3.1Feature A5
3.2Feature B6
4Technical Design6
4.1System Architecture6
4.2Class Diagram7
4.3Database Diagram8
5Administrative Data8
5.1Server8
5.2Database8
5.3Other8
6Reusable Codes8
6.1FB Module8
6.2Blablabla Module9
7Other Notes9
￼
 
1	Introduction

Game Incremental, yaitu sebuah game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Di sini kita akan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player.

1.1	Purpose & Objective

Incremental Game dibuat untuk pemain casual, yang memiliki kegemaran untuk pemain yang menyukai game dengan tipe collecting. 
Pemain hanya perlu melakukan tap pada area layar dan akan menghasilkan coin. Hal lain yang membuat game ini cukup menarik karena kita bisa adu score dengan orang lain.

1.2	Project Scope

Pada game ini diimplementasikan fitur-fitur berikut :
•	Collect score dari tap
•	Increment score dari hasil tap
•	Unlock Level sesuai ketentuan jumlah gold
•	Pop Up animasi achievment

2	Technical Overview
2.1	Target System Requirements
Platform/OS: Android 4.4 API level 16
RAM: 512 mb
2.2	Tools Used
Users	Tool	Use
Programmer	Unity	Unity 2018.3.3f1
Programmer	Firebase	Cloud Data base
2.3	Engines & Middleware
Incremental game dibuat menggunakan Unity 2D game engine. D
2.4	File Format
	Extension	Description
Assets	.png	Image used in game
Code Script	.cs	Game Scripts

2.5	Technical Code
2.5.1	Technical specification
Type	Description
Platform	Android Mobile
Programming Language	C#

 

3	Technical Feature
3.1	Auto Collect System
Penjelasan fitur dan problem yang dihadapi, dan solusinya

Pada Incremental Game, pemain bisa menambahkan Gold dengan cara melakukan tap pada area tertentu, kemudian pemain dapat meningkatkan pendapatan gold dengan cara Unlock Level tertentu sesuai yang ada ketentuan baru bisa dibuka dengan jumlah Gold sudah dicapai.
3.1.1	Implementation 1 – Game Manager Script

Di mana pembuatan script yang bertujuan bertambahnya jumlah Gold dan diakumulasikan pada Info gold yang kita miliki
3.1.2	Solution 2
Pembuatan UI Score dan Layar Tap Area 
3.1.3	Selected Implementation

Solusi yang dipilih dan alasannya

Game manger sudah pasti ditujukan untuk mengatur pola permainan yang dibuat atau dirancang di dalam script. Hal ini bertujuan agar pola permainan dibentuk. Kemudian pembuatan UI Score agar pemain mengetahui jumlah score Gold yang ia miliki yang nantinya dapat di tukar untuk tahap atau level berikutnya.

3.2	Unlock Level
Setelah pemain mendapatkan atau mengumpulkan Gold yang didapat dari hasil tap-tap bisa digunakan untuk Unlock level berikutnya, di mana level berikut nya memiliki feedback, yaitu score gold yang didapat akan bertambah dan proses pengumpulan gold akan semakin cepat.

3.2.1	Implementation 1 – Unlock Level
Pembuatan UI button untuk proses Unlock level dan penambahan proses transisi animasi di mana ketika kita klik button berubah warna.
3.2.2	Solution 2
Penambahan Unlock Resource ketika sudah melakukan unlock level dengan meng-klik button maka feedback yang didapat dari hasil unlock level pemain akan mendapatkannya. 
Proses ini dilakukan dengan cara penambahan script dan penambahan konfigurasi pada unity.
3.2.3	Selected Implementation

Penambahan Button bertujuan agar pemain bisa menentukan mau unlock ke level berikutnya. Hal ini juga akan terhubung dengan feedback yang didapat setelah unlock level tertentu dimana jumlah gold yang didapat lebih banyak dari level sebelumnya.


4	Technical Design
4.1	Class Diagram
 ![](https://cdn.discordapp.com/attachments/888702742447669259/895505155871637504/CDFireBAseINC.drawio.png)


4.2	Activity Diagram
 https://cdn.discordapp.com/attachments/888702742447669259/895505150481948732/ACtDiagramInc.drawio.png




5	Administrative Data
5.1	Server
Item	Value	Note
Host IP		
Domain name		
Username		
Password		
5.2	Database
Item	Value	Note
Host IP		
Domain name		
Server username		
Sserver password		
DB username		
DB password		
5.3	Other
Item	Value	Note
Google store account		
Apple developer id		
Username		
Password		

6	Reusable Codes
Dokumentasikan seluruh reusable code dalam project bila ada.

6.1	Modul A
6.1.1	Description
Modul ini digunakan untuk mengimplementasikan dsb
Modul ini terdiri dari class bernama 

6.1.2	How to Use


7	Other Notes
Notes lain yang perlu dicatat dalam project yang ada.
 

