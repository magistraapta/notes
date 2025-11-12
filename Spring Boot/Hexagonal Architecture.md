### **Hexagonal Architecture**

**Hexagonal Architecture** adalah sebuah arsitektur perangkat lunak yang terdiri atas dua komponen utama, yaitu **Core** dan **Adapter**. Tujuan dari arsitektur ini adalah untuk mempermudah proses pengembangan dengan memisahkan logika inti aplikasi dari berbagai dependensi eksternal, seperti database, antarmuka pengguna, atau layanan pihak ketiga.

---
# Main Components
## Core
**Core** berisi _business logic_ dari sebuah modul dan biasanya terdiri atas:
- **Domain**: berisi _entities_ atau _models_ yang merepresentasikan konsep utama dalam modul.
- **Port**: berisi _interfaces_ yang digunakan sebagai kontrak yang harus diimplementasikan oleh komponen **Adapter**.
- **Service**: berisi logika implementasi dari suatu modul berdasarkan aturan bisnis yang telah didefinisikan di _Domain_.
---
## Adapter
**Adapter** berfungsi sebagai penghubung antara **Core** dan komponen eksternal. Biasanya terdiri dari:
- **Handler**: menangani interaksi dari luar (misalnya permintaan HTTP atau event).
- **Repository**: mengatur interaksi dengan penyimpanan data seperti database atau cache.