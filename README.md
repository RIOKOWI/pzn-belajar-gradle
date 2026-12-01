# Gradle
[https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI](https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI)

# Pengenalan Gradle
## Pengenalan Build Automation
- Build Automation adalah proses meng-otomatisasi tahapan pembuatan software dan hal-hal yang berhubungan dengannya, seperti: kompilasi source code menjadi binary  code, mem-package binary code menjadi distribution file, membuat dokumentasi, menjalankan automated test sampai manajemen dependency.

## Kompilasi Source Code
[https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g88441bcf11_0_308#slide=id.g88441bcf11_0_308](https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g88441bcf11_0_308#slide=id.g88441bcf11_0_308)


## Mem-Package Binary File
[https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g88441bcf11_0_313#slide=id.g88441bcf11_0_313](https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g88441bcf11_0_313#slide=id.g88441bcf11_0_313)


## Membuat Dokumentasi
[https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g88441bcf11_0_323#slide=id.g88441bcf11_0_323](https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g88441bcf11_0_323#slide=id.g88441bcf11_0_323)

## Menjalankan Automated Test
[https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g88441bcf11_0_328#slide=id.g88441bcf11_0_328](https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g88441bcf11_0_328#slide=id.g88441bcf11_0_328)

## Management Dependency
[https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g88441bcf11_0_333#slide=id.g88441bcf11_0_333](https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g88441bcf11_0_333#slide=id.g88441bcf11_0_333)


## Contoh Build Automation Tool
- Gradle
- Apache Maven
- Apache Ivy


## Pengenalan Gradle
- Gradle adalah salah satu build automation yang free dan open source
- Gradle menggunakan bahasa pemrograman Groovy atau Kotlin untuk mendefinisikan build script nya
- Gradle saat ini sangat populer di kalangan Developer Android
- Gradle menggunakan JVM sebagai fondasi dasar
- [https://gradle.org/](https://gradle.org/)


## Teknologi yang Didukung
Gradle mendukung build automation untuk banyak teknologi, seperti :
- JVM (Java, Groovy, Kotlin, Scala)
- Android
- C++
- Swift

--- 

# Struktur Project
## Struktur Project
# Project Structure
```
pzn-belajar-gradle/
├── gradle # folder yang berisikan versi gradle nya
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties # versi gradle tersimpan yang nantinya tidak usah download gradle manual
├── src # folder untuk menyimpan semua project
│   ├── main # untuk menyimpan source code utama
│   │   ├── kotlin # folder untuk menyimpan file kotlin
│   │   │   └── pzn
│   │   │       └── belajar
│   │   │           └── gradle
│   │   └── resources # folder untuk menyimpan bukan file kode program, contoh asset gambar, dll
│   └── test # untuk menyimpan source code/file-file unit test
│       ├── kotlin # folder untuk menyimpan file kotlin unit test
│       │   └── pzn
│       │       └── belajar
│       │           └── gradle
│       └── resources # folder untuk menyimpan asset gambar, dll untuk unit test.
├── build.gradle.kts # build script gradle project ini
├── gradlew
├── gradlew.bat
├── README.md
└── settings.gradle.kts # menambah module baru
```

---


# Gradle Task
## Task
- Perintah-perintah di gradle itu berbasis tasks
- Kita bisa menjalankan task di gradle dengan menggunakan perintah : gradle  namatask
- Jika kita ingin melihat daftar task yang tersedia di gradle, kita bisa menggunakan perintah : 
```
gradle tasks --all # untuk lihat semua task/command gradle
gradle compileKotlin # untuk compile kode kotlin
```

## Membuat Tasks
- Gradle menggunakan kotlin sebagai DSL 
- Oleh karena itu, kita juga bisa membuat task menggunakan bahasa kotlin
- Kita cukup menambahkan task yang kita inginkan di file build.gradle.kts

## Kode : Membuat Kotlin
```kotlin
tasks.register("hellobob") {
    doFirst{
        println("Hello")
    }
    doLast{
        println("Resbob")
    }
}
```

```
gradle hellobob # menjalankan task yang di buat
```

contoh di file :
- [src\main\kotlin\pzn\belajar\gradle\App.kt](src\main\kotlin\pzn\belajar\gradle\App.kt)
- [build.gradle.kts](build.gradle.kts)

---

# Gradle Properties
## Gradle Properties
- Gradle mendukung konfigurasi menggunakan file gradle.properties
- Secara otomatis kita bisa mengambil data konfigurasi dari gradle.properties


## Kode : Gradle Properties
```kotlin
author=Rio Achyar
email=resbuy69@gmail.com
```

## Kode : Menggunakan Gradle Properties
```kotlin
tasks.register("author"){
    val author: String by project // membuat val yang berisi string dari gradle properties
    val email: String by project // membuat val yang berisi string dari gradle properties
    doFirst {
        println(author) // tampilkan isi dari variabel
    }
    doLast {
        println(email) // tampilkan isi dari variabel
    }
}
```

*note: properties ini nilai untuk project bukan aplikasi, cuma sebatas nentuin versi app dan nama app

contoh di file :
- [gradle.properties](gradle.properties)
- [build.gradle.kts](build.gradle.kts)


---


# Build Project
## Build Project
- Saat kita membuat project biasanya akan ada 2 jenis kode yang kita buat, kode program nya, dan kode testing nya
- Gradle mendukung kedua hal ini

## Menjalankan Kompilasi Program
```
gradle classes
```

## Menjalankan Unit Test
```
gradle test
```

*note: pastikan tidak ada error code saat di compile

---


# Dependency Management
## Dependency Management
- Proyek  aplikasi jarang sekali berdiri sendiri, biasanya membutuhkan dukungan dari pihak lain, seperti tool atau library
- Tanpa build tool seperti Gradle, untuk menambahkan library dari luar, kita harus melakukannya secara manual
- Gradle mendukung dependency management, dimana kita tidak perlu me-manage secara manual proses penambahkan dependency (tool atau library) ke dalam proyek aplikasi kita

## Dependency Management
[https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g8d79805457_0_79#slide=id.g8d79805457_0_79](https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g8d79805457_0_79#slide=id.g8d79805457_0_79)

## Repository
[https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g8d79805457_0_85#slide=id.g8d79805457_0_85](https://docs.google.com/presentation/d/1zyf2vwa3Lzk-5ydJ6nOXtyEw4B8IXjc5Ia3bz-4F-QI/edit?slide=id.g8d79805457_0_85#slide=id.g8d79805457_0_85)


## Kode : Menambah Repository
```kotlin
repositories {
    // Use jcenter for resolving dependencies.
    // You can declare any Maven/Ivy/file repository here.
    jcenter()
    mavenCentral()
    google()
}
```

## Dependency Configuration
Secara garis besar ada 2 jenis configuration untuk dependency di Gradle (sebenarnya masih banyak, cuma yang biasa digunakan ada 2)
- implementation, adalah dependency yang digunakan oleh kode program kita
- testImplementation, adalah dependency yang digunakan oleh  kode unit test kita

## Kode : Menambah Dependency
```kotlin
dependencies {
    // Align versions of all Kotlin components
    implementation(platform("org.jetbrains.kotlin:kotlin-bom"))

    // Use the Kotlin JDK 8 standard library.
    implementation("org.jetbrains.kotlin:kotlin-stdlib-jdk8")

    // Use the Kotlin test library.
    testImplementation("org.jetbrains.kotlin:kotlin-test")

    // Use the Kotlin JUnit integration.
    testImplementation("org.jetbrains.kotlin:kotlin-test-junit")

    // gson
    implementation("com.google.code.gson:gson:2.10.1")
}
```

```
pkg:maven/com.google.code.gson/gson@2.15.0 # full package url yang di dapat
com.google.code.gson/gson@2.15.0 # ini yang di masukin depedecies, agar bisa di build
gradle build # untuk download dependencies yang sudah di tambahkan
```

## Mencari Dependency
- [https://search.maven.org/](https://search.maven.org/)
- [https://mvnrepository.com/](https://mvnrepository.com/)


contoh di file :
- [build.gradle.kts](build.gradle.kts)
- [src\main\kotlin\pzn\belajar\gradle\App.kt](src\main\kotlin\pzn\belajar\gradle\App.kt)

---


# Membuat Distribution File
## Membuat Distribution File
- Hal terakhir yang akan kita lakukan setelah aplikasi kita selesai adalah membuat distribution file
- Distribution file ini yang nanti akan kita distribusikan untuk di install di komputer client atau server misalnya

## Membuat Distribution File
```
gradle distTar
gradle distZip
```
- Hasil distribution file bisa kita lihat di direktori build/distributions
- isinya setelah di extract adalah script untuk running aplikasi dan sekumpulan library

```
PS C:\Users\owi\pzn-belajar-gradle> cd build\distributions 
PS C:\Users\owi\pzn-belajar-gradle\build\distributions> tar -xf pzn-belajar-gradle.zip # extract distribution file
PS C:\Users\owi\pzn-belajar-gradle> cd build\distributions\pzn-belajar-gradle
PS C:\Users\owi\pzn-belajar-gradle\build\distributions\pzn-belajar-gradle> ./bin/pzn-belajar-gradle # run distribution file
Hello world.       
belajar kotlin
```

contoh di folder :
- [build\distributions](build\distributions)

--- 


# Multi Module Project
## Multi Module Project
- Saat aplikasi kita sudah sangat besar, kadang ada baiknya kita buat aplikasi dalam bentuk modular
- Misal kita pisahkan module model, controller, view, service, repository, dan lain-lain
- Untungnya, Gradle mendukung pembuatan project multi module

## Membuat Module Baru
- Untuk membuat module baru, di dalam project yang sudah ada, kita hanya tinggal membuat folder baru, lalu buat gradle project baru menggunakan perintah gradle init
- dalam bentuk library bukan application

```
C:\Users\owi\pzn-belajar-gradle\belajar-gradle-model>gradle init
Starting a Gradle Daemon, 2 incompatible and 1 stopped Daemons could not be reused, use --status for details

Select type of project to generate:
  1: basic
  2: application
  3: library
  4: Gradle plugin
Enter selection (default: basic) [1..4] 3

Select implementation language:
  1: C++
  2: Groovy
  3: Java
  4: Kotlin
  5: Scala
  6: Swift
Enter selection (default: Java) [1..6] 4

Select build script DSL:
  1: Groovy
  2: Kotlin
Enter selection (default: Kotlin) [1..2] 2

Project name (default: belajar-gradle-model):
Source package (default: belajar.gradle.model):

BUILD SUCCESSFUL in 50s
2 actionable tasks: 2 executed
C:\Users\owi\pzn-belajar-gradle\belajar-gradle-model>cd ..

C:\Users\owi\pzn-belajar-gradle>cd belajar-gradle-util

C:\Users\owi\pzn-belajar-gradle\belajar-gradle-util>gradle init

Select type of project to generate:
  1: basic
  2: application
  3: library
  4: Gradle plugin
Enter selection (default: basic) [1..4] 3

Select implementation language:
  1: C++
  2: Groovy
  3: Java
  4: Kotlin
  5: Scala
  6: Swift
Enter selection (default: Java) [1..6] 4

Select build script DSL:
  1: Groovy
  2: Kotlin
Enter selection (default: Kotlin) [1..2] 2

Project name (default: belajar-gradle-util):
Source package (default: belajar.gradle.util):

BUILD SUCCESSFUL in 27s
2 actionable tasks: 2 executed
C:\Users\owi\pzn-belajar-gradle\belajar-gradle-util>
```

## Menambahkan Modul ke Project Utama
```kotlin
rootProject.name = "pzn-belajar-gradle"

include("belajar-gradle-model")
include("belajar-gradle-util")
```

## Menambahkan Modul ke Dependency
```kotlin
// add modules
    implementation(project(":belajar-gradle-util"))
    implementation(project(":belajar-gradle-model"))
```

## Menjalankan Task untuk Modul
- Untuk menjalankan task spesifik untuk module tertentu, kita bisa menambahkan nama module diikuti dengan :namatasks, misal :
```
gradle namamodule:nama-task
```

contoh di file :
- [belajar-gradle-model](belajar-gradle-model)
- [belajar-gradle-util](belajar-gradle-util)
- [settings.gradle.kts](settings.gradle.kts)
- [belajar-gradle-model\src\main\kotlin\belajar\gradle\model\Product.kt](belajar-gradle-model\src\main\kotlin\belajar\gradle\model\Product.kt)
- [belajar-gradle-util\src\main\kotlin\belajar\gradle\util\StringUtil.kt](belajar-gradle-util\src\main\kotlin\belajar\gradle\util\StringUtil.kt)
- [src\main\kotlin\pzn\belajar\gradle\App.kt](src\main\kotlin\pzn\belajar\gradle\App.kt)
- [build.gradle.kts](build.gradle.kts)




