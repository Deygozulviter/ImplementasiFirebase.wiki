**Technical Game Design**

**Content version history**
| Time  | Ver | Author | Changes |
| ------------- | ------------- | ------------- | ------------- |
| 03-10-2021 | 0.1 | Deygo | Push |
| | | | |

**Table of Content**

Content version history

Table of Content

**1 Introduction**

      1.1Purpose & Objective

      1.2 Project Scope

**2 Technical Overview**

      2.1 Target System Requirement

      2.2 Tool Used

      2.3 Engines and Middleware

      2.4 File Format

      2.5 Technical code

**3 Technical Feature**

      3.1 Feature

               3.1.1 Solution 1

               3.1.2 Solution 2

               3.1.3 Selected Implementation

**4 Technical Design**

       4.1Class Diagram

       4.2Activity Diagram

**5 Administrative Data**

       5.1Server

       5.2Database

       5.3Other

**6 Reusable Codes**

       6.1Modul A

               6.1.1 Description

               6.1.2 How to Use

**7 Other Notes**




**1 Introduction**
Game incremental Game adalah sebuah game TapTap dimana player diharuskan untuk mengklik/Tap koin untuk mendapatkan score.

        1.1Purpose & Objective
Incremental game ditargetkan untuk pemain terutama pemain yang sedang jenuh dan ingin memainkan game simple di sela-sela aktifitas para pemain.
Target ytama dalam game ini untuk mendapatkan score sebanyak mungkin dan dapat membuka ke-4 level yang tersedia. Pemain hanya perlu TapTap koin dilayar untuk mendapat score

        1.2 Project Scope
Pada game ini akan di implementasikan fitur sebagai berikut :

• TapTap layar

• Automatic Source Coin

• Koin

• Achievement

**2 Technical Overview**
         2.1 Target System Requirement
Platform/OS : Android 9.0 API Level 28 dengan minimum target Android 4.1 API Level 16
RAM : 512

         2.2 Tool Used
| Users  | Tool | Use |
| ------------- | ------------- | ------------- |
| prog  | Java SDK  | jdk_v1.8.0 and jre_v1.8.0 |
| prog  | Unity  | Ver 2018.3.3f1 |

        2.3 Engines
Game ini dibuat menggunakan unity

        2.4 File Format
| Asset  | .png  | image used in game |
| ------------- | ------------- | ------------- |
| Code Scripts  | .cs  | Game Script |

        2.5 Technical Code
             2.5.1 Technical Spesification
| Platform  | Android Mobile  |
| ------------- | ------------- |
| Programming Language  | C#  |

        **3 Technical Feature**
            3.1 Feature
Adanya koleksi score dengan mengklik pada koin tentunya akan membuang banyak waktu jika hanya terpaut pada TapTap Coin pada pemain. Maka dari itu dibutuhkan fitur yang dapat mempermudah dalam mendapatkan score, sehingga memberikan pengalaman kenaikan score setiap feature baru dibuka.

            3.1.1 Solution 1
Dalam game ditambahkan fitur autocollect system, dengan fitur tersebut pemain tetap mendapatkan score walaupun tidak sedang menTap koin tersebut. Dan itu akan memepermudah player dalam meningkatkan scorenya.

            3.1.2 Solution 2
Dalam game diberikan pula resource upgrade yang dapat memberikan peningkatan score secara signifikan guna memberikan challange kepada player untuk dapat membuka semua resource yang ada.

            3.1.3 Selected Implementation
Dalam solusi kedua memberikan pengalaman lebih baik dalam meningkatkan score player, dengan begitu player dapat merasakan Fun dalam bermain dan tidak jenuh jika hanya dengan menTap coin pada layar.

            **4 Technical Design**

                   4.1Class Diagram
Diagram class untuk menggambarkan fitur yang ada dalam game.

                   4.2Activity Diagram
Diagram aktivitas untuk menggambarkan alur  permainan dalam game incremental Tap

            **5 Administrative Data**
                   5.1Server
| Item | Value | Note |
| ------------- | ------------- | ------------- |
| Host IP | | |
| Domain name | | |
|Username | | |
|Password | | |

                  5.2Database
| Item | Value | Note |
| ------------- | ------------- | ------------- |
| Host IP | | |
| Domain name | | |
| Server username | | |
| Server password | | |
| DB username | | |
| DB password | | |

                 5.3Other
| Item | Value | Note |
| ------------- | ------------- | ------------- |
| Google store account | | |
| Apple developer id | | |
| Username | | |
| Password | | |

          **6 Reusable Codes**
Dokumentasikan seluruh reusable code dalam project bila ada.

             6.1Modul A
                  6.1.1 Description
Modul ini digunakan untuk mengimplementasikan dsb
Modul ini terdiri dari class bernama

                  6.1.2 How to Use
Install game incremental di android lalu mainkan dengan cara di TapTap pada coin dan data secara otomatis tersimpan di cloud jika ada koneksi internet dan otomatis tersimpan pula di local data sehingga dapat dilanjutkan kembali.

         **7 Other Notes**
Notes lain yang perlu dicatat dalam project yang ada.