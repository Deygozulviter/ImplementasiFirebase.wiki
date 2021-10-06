## Technical Game Design


##1 Introduction
Game incremental Game adalah sebuah game TapTap dimana player diharuskan untuk mengklik/Tap koin untuk mendapatkan score.

        1.1 Purpose & Objective
Incremental game ditargetkan untuk pemain terutama pemain yang sedang jenuh dan ingin memainkan game simple di sela-sela aktifitas para pemain.
Target ytama dalam game ini untuk mendapatkan score sebanyak mungkin dan dapat membuka ke-4 level yang tersedia. Pemain hanya perlu TapTap koin dilayar untuk mendapat score

        1.2 Project Scope
Pada game ini akan di implementasikan fitur sebagai berikut :
• TapTap layar
• Automatic Source Coin
• Koin
• Achievement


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

        3 Technical Feature
            3.1 Fitur A
Penjelasan fitur dan problem yang dihadapi, dan solusinya
Pada game, koin akan selalu dihasilkan dengan cara tap pada game namun itu akan membuang
waktu yang cukup lama untuk mengumpulkan koin sebanyak mungkin.

            3.1.1 Solution 1
Pada game diberikan fitur autocollect system, dengan fitur itu meski pemain tidak tap area bermain
tetap bisa mendapatkan pemasukan koin meski dengan jumlah yang ditentukan oleh system autocollect
tsb.
            3.1.2 Solution 2
Pada game diberikan fitur upgrade item, dengan ini pemain mampu meningkatkan system autocollect
bahkan bisa mendapatkan pendapatan koin dalam sekali klik dengan jumlah banyak berdasarkan level
peningkatan item yang sudah dibeli sebelumnya.
            3.1.3 Selected Implementation
Solusi kedua tampak lebih memiliki sisi FUN terdahadap pemain yang mana bisa meningkatkan
kemampuan tap dalam mengumpulkan koin dengan berinteraksi langsung kepada game.

            4 Technical Design

                   4.1Class Diagram

                   4.2Activity Diagram

            5 Administrative Data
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

          6 Reusable Codes
Dokumentasikan seluruh reusable code dalam project bila ada.
             6.1Modul A
                  6.1.1 Description
Modul ini digunakan untuk mengimplementasikan dsb
Modul ini terdiri dari class bernama
                  6.1.2 How to Use

         7 Other Notes
Notes lain yang perlu dicatat dalam project yang ada.