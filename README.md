# BambangShop Publisher App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases and methods to access the databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a basic functionality that makes BambangShop work: ability to create, read, and delete `Product`s.
This repository already contains a functioning `Product` model, repository, service, and controllers that you can try right away.

As this is an Observer Design Pattern tutorial repository, you need to implement another feature: `Notification`.
This feature will notify creation, promotion, and deletion of a product, to external subscribers that are interested of a certain product type.
The subscribers are another Rocket instances, so the notification will be sent using HTTP POST request to each subscriber's `receive notification` address.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Publisher" folder.
This Postman collection also contains endpoints that you need to implement later on (the `Notification` feature).

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    APP_INSTANCE_ROOT_URL="http://localhost:8000"
    ```
    Here are the details of each environment variable:
    | variable              | type   | description                                                |
    |-----------------------|--------|------------------------------------------------------------|
    | APP_INSTANCE_ROOT_URL | string | URL address where this publisher instance can be accessed. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)

## Mandatory Checklists (Publisher)
-   [ ] Clone https://gitlab.com/ichlaffterlalu/bambangshop to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [ ] Commit: `Create Subscriber model struct.`
    -   [ ] Commit: `Create Notification model struct.`
    -   [ ] Commit: `Create Subscriber database and Subscriber repository struct skeleton.`
    -   [ ] Commit: `Implement add function in Subscriber repository.`
    -   [ ] Commit: `Implement list_all function in Subscriber repository.`
    -   [ ] Commit: `Implement delete function in Subscriber repository.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-1" questions in this README.
-   **STAGE 2: Implement services and controllers**
    -   [ ] Commit: `Create Notification service struct skeleton.`
    -   [ ] Commit: `Implement subscribe function in Notification service.`
    -   [ ] Commit: `Implement subscribe function in Notification controller.`
    -   [ ] Commit: `Implement unsubscribe function in Notification service.`
    -   [ ] Commit: `Implement unsubscribe function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-2" questions in this README.
-   **STAGE 3: Implement notification mechanism**
    -   [ ] Commit: `Implement update method in Subscriber model to send notification HTTP requests.`
    -   [ ] Commit: `Implement notify function in Notification service to notify each Subscriber.`
    -   [ ] Commit: `Implement publish function in Program service and Program controller.`
    -   [ ] Commit: `Edit Product service methods to call notify after create/delete.`
    -   [ ] Write answers of your learning module's "Reflection Publisher-3" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Publisher) Reflections

#### Reflection Publisher-1

1. Dalam Observer pattern dari buku Head First Design Pattern, Subscriber didefinisikan sebagai interface. Namun, dalam kasus BambangShop ini, menurut saya kita bisa saja hanya menggunakan satu Model struct saja tanpa perlu trait/interface. Alasannya karena di BambangShop ini hanya ada satu jenis Subscriber yang perilakunya seragam, yaitu menerima notifikasi melalui HTTP request ke URL-nya. Kalau misalnya nanti ada beberapa tipe Subscriber yang punya cara berbeda dalam menerima notifikasi (misal ada yang lewat email, ada yang lewat webhook, dsb.), baru kita perlu mendefinisikan trait agar setiap tipe bisa mengimplementasikan behaviour-nya sendiri. Tapi untuk sekarang, single Model struct sudah cukup.

2. Menurut saya, penggunaan `DashMap` (atau HashMap secara umum) memang diperlukan dan lebih tepat dibandingkan `Vec` dalam kasus ini. Karena `id` pada Program dan `url` pada Subscriber harus unique, kita perlu bisa melakukan pengecekan duplikasi secara efisien. Kalau pakai `Vec`, setiap kali mau cek apakah suatu id/url sudah ada, kita harus iterasi seluruh list yang kompleksitasnya O(n). Sedangkan kalau pakai `DashMap`, lookup-nya O(1) karena berbasis hash. Selain itu, operasi `remove` juga lebih efisien di HashMap. Jadi penggunaan `DashMap` di sini sudah tepat.

3. `DashMap` dan Singleton pattern sebenarnya menyelesaikan masalah yang berbeda. Singleton pattern memastikan bahwa hanya ada satu instance dari suatu objek — dan memang `lazy_static` yang kita gunakan sudah mengimplementasikan Singleton pattern untuk variabel `SUBSCRIBERS`. Namun, Singleton saja tidak cukup karena kita juga butuh thread safety saat mengakses data di dalamnya. Di Rust, compiler sangat ketat soal thread safety, jadi kita tidak bisa sembarang pakai `HashMap` biasa di dalam `lazy_static` karena `HashMap` tidak thread-safe. `DashMap` menyediakan concurrent HashMap yang aman diakses dari banyak thread tanpa perlu manual locking. Jadi kita tetap butuh `DashMap` — Singleton pattern saja tidak menyelesaikan masalah thread safety.

#### Reflection Publisher-2

1. Pemisahan "Service" dan "Repository" dari "Model" dilakukan untuk menerapkan prinsip *Single Responsibility Principle* (SRP) dan *Separation of Concerns*. Jika digabung, Model akan menjadi terlalu kompleks karena menangani banyak hal sekaligus: merepresentasikan data, cara menyimpan/mengambil data dari database, serta business logic. Dengan memisahkannya, Model fokus sebagai wadah data (Data Transfer Object), Repository khusus untuk interaksi dengan database atau storage, dan Service khusus untuk menangani business logic dari aplikasi. Hal ini membuat *codebase* jauh lebih terstruktur, mudah dikelola, dan *testable*.

2. Jika kita hanya menggunakan Model, maka seluruh fungsionalitas aplikasi akan menumpuk dalam satu tempat (sering disebut masalah *fat/bloated model*). Misalnya, saat interaksi antara `Program` dan `Subscriber` untuk mengirimkan `Notification`, masing-masing model akan saling memanggil *query database* atau memicu proses bisnis internal model lain secara langsung. Hal ini menyebabkan *high coupling* (sangat bergantung satu sama lain), sehingga jika ada satu tahapan kecil pada logic bisnis notifikasi yang berubah, kita berisiko harus menyentuh banyak bagian dari kode struktur Model `Program` maupun `Subscriber`. Kodenya akan berpotensi menjadi "spaghetti" dan rentan *bugs*.

3. Ya, saya telah menggunakannya. Postman sangat membantu agar kita dapat mensimulasikan aksi *client* dalam menguji endpoint REST API secara langsung (mengirim HTTP Request GET/POST/PUT/DELETE) tanpa harus repot mendevelop aplikasi *frontend* terlebih dahulu. Fitur Postman yang terasa sangat berguna untuk *Group Project* nantinya adalah **Postman Collections** (untuk mengelompokkan dokumentasi API kita agar bisa di-share ke tim), **Environments** (untuk memisahkan *base url* saat testing di local vs deployment staging), dan **Automated Testing Scripts** yang bisa dieksekusi setiap ada *request*.

#### Reflection Publisher-3

1. Di tutorial ini, kita menggunakan Push model. Publisher (NotificationService) secara langsung mengirimkan (push) data (berupa payload Notification) ke subscriber melalui request HTTP POST setiap kali ada event yang terjadi (seperti create, delete, atau promosi produk).

2. Jika kita menggunakan Pull model:

    - **Kelebihan**: Subscriber tidak akan kewalahan menerima terlalu banyak notifikasi sekaligus karena mereka bisa menarik (pull) data kapan pun mereka siap. Ini jauh lebih aman untuk menjaga beban (load) di sisi subscriber.

    - **Kekurangan**: Notifikasinya menjadi tidak real-time. Subscriber harus terus-menerus melakukan polling (bertanya berkali-kali) ke server untuk mengecek apakah ada update baru. Hal ini sangat membuang-buang sumber daya jaringan dan komputasi, terutama ketika sedang tidak ada data baru sama sekali.

3. Jika kita tidak menggunakan multi-threading (thread::spawn), program akan mengirimkan notifikasi secara berurutan (satu per satu / synchronous). Jika jumlah subscriber-nya sangat banyak atau ada URL subscriber yang lambat merespons (misal karena server mereka down), proses ini akan memblokir thread utama. Akibatnya, admin/pemilik toko yang baru saja menekan tombol "create" atau "publish" harus menunggu sangat lama loading-nya hanya untuk mendapatkan respons success dari API kita.