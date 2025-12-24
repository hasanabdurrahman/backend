Dokumen Perencanaan Backend: Proyek "Rukita Clone"

    Catatan: Dokumen ini dirancang untuk digunakan sebagai acuan utama dan basis prompting dalam pengembangan backend platform properti dengan fitur 99% mirip Rukita.co. Tech stack yang dipilih adalah Ruby on Rails, PostgreSQL, di-deploy menggunakan Docker di VPS Contabo melalui Coolify.io.

1. Ikhtisar Proyek

Membangun backend untuk aplikasi penyewaan properti (seperti kos, apartemen, dan rumah) yang memiliki fitur dan alur kerja 99% mirip dengan Rukita.co. Sistem ini akan menghubungkan pemilik properti (Landlord) dengan penyewa (Tenant), menyediakan fitur pencarian, pemesanan, pembayaran, dan manajemen properti.
2. Analisis Viabilitas Tech Stack & Infrastruktur

Pertanyaan: Apakah Rukita.co dengan tech stack Ruby on Rails dan PSQL di Contabo dan Coolify dapat diimplementasikan?

Jawaban: YA, sangat dapat.

    Ruby on Rails: Sempurna untuk aplikasi database-driven yang kompleks. Konvensinya (MVC, ActiveRecord) mempercepat pengembangan. Ekosistem gem yang kaya akan membantu dalam implementasi fitur-fitur seperti autentikasi, upload gambar, dan API.
    PostgreSQL: Database yang powerful, andal, dan skalabel. Kemampuannya dalam menangani query kompleks dan tipe data seperti JSONB akan sangat berguna untuk menyimpan atribut properti yang fleksibel.
    Contabo VPS: Memberikan kontrol penuh atas lingkungan server dengan biaya yang sangat kompetitif. Kita bisa menginstal semua yang dibutuhkan (Docker, Nginx, dll).
    Coolify.io: Ini adalah kunci suksesnya. Coolify bertindak sebagai "PaaS" (Platform as a Service) yang kita host sendiri. Ia akan mengotomatiskan:
        Deployment: Pull dari Git, build image Docker, dan jalankan aplikasi.
        SSL: Otomatis mengeluarkan dan memperbarui sertifikat SSL Let's Encrypt.
        Reverse Proxy: Mengkonfigurasi Nginx untuk mengarahkan traffic ke aplikasi kita.
        Manajemen Database: Bisa menjalankan PostgreSQL sebagai container terpisah.
        Monitoring: Menyediakan log dan status aplikasi.
        CI/CD Sederhana: Setiap git push ke branch tertentu bisa memicu deployment.

Kombinasi ini memberikan keseimbangan antara kontrol, biaya, dan kemudahan manajemen.
3. Pemecahan Fitur Inti (Core Features)

Sistem ini akan dibangun dengan mengikuti Standar Kode Backend Vibe — Complete Guide yang telah Anda tetapkan, dengan fokus pada arsitektur yang bersih dan terpisah (Clean/Hexagonal).

Alur utama: Migration (if have) -> Controller (otorisasi) → Input/DTO (validasi) → Service/Use Case (bisnis) → Output(payload) → Model (domain/persistensi)

Sistem akan memiliki beberapa peran utama: Tenant (Pencari Kos), Landlord (Pemilik Kos), dan Admin.
3.1. Module Authentication (User Management)

    Registrasi & Autentikasi: Pengguna login dari akun yang di buatkan oleh Role admin sehingga role Owner(alias User) dapat login untuk Melihat Info Dashboard Nantinya.
Role Admin
1. Login, Get Me, Logout
2. Admin Role can CRUD for Account Owner (Feature Management Owner(User))

Role Owner (Alias User)
1. Login, Get Me, Logout

3.2. Manajemen Properti (Property Management) - untuk Landlord

    CRUD Properti: Landlord bisa membuat, melihat, mengedit, dan menghapus properti (Kos, Apartemen).
    Detail Properti: Alamat lengkap, tipe (putra/putri/campur), deskripsi, fasilitas umum, aturan, foto-foto, lokasi peta (latitude/longitude).
    Manajemen Kamar: Dalam satu properti, Landlord bisa menambahkan beberapa tipe kamar dengan harga, ukuran, dan ketersediaan yang berbeda.
    Upload Foto/Gambar: Sistem untuk mengupload dan mengelola galeri foto properti menggunakan Active Storage.

3.3. Pencarian & Filter (Search & Filtering) - untuk Tenant

    Pencarian Berdasarkan Lokasi: Pencarian properti berdasarkan nama kota, area, atau universitas terdekat.
    Filter Detail: Filter berdasarkan tipe properti (kos/apartemen), tipe hunian (putra/putri/campur), rentang harga, fasilitas (AC, WiFi, dll).
    Pengurutan (Sorting): Urutkan hasil berdasarkan harga (termurah/termahal) atau relevansi.

3.4. Pemesanan & Transaksi (Booking & Transactions)

    Alur Pemesanan:
        Tenant memilih properti dan kamar.
        Tenant memilih tanggal mulai sewa (durasi sewa, misalnya bulanan).
        Sistem menghitung total harga (harga kamar * durasi + biaya lain).
        Tenant mengajukan pemesanan.
        Landlord menerima/menolak pemesanan.
    Status Pemesanan: pending, confirmed_by_landlord, cancelled, completed.
    Integrasi Pembayaran (Opsional, untuk MVP v2): Integrasi dengan Payment Gateway Xendit untuk pembayaran DP atau penuh. Untuk MVP, bisa "manual transfer" dulu.

3.5. Ulasan & Rating (Reviews & Ratings)

    Tenant yang sudah pernah menyewa bisa memberikan ulasan dan rating (1-5 bintang) untuk properti.
    Rating rata-rata akan ditampilkan di halaman detail properti.

3.6. Panel Admin (Admin Dashboard)

    Manajemen Pengguna: Melihat, menonaktifkan, menghapus pengguna.
    Manajemen Properti: Menyetujui/menolak properti baru, melihat semua properti yang ada.
    Manajemen Transaksi: Melihat semua transaksi, menangani masalah.
    Laporan: Laporan pendapatan (jika ada komisi), statistik pengguna, dll.

4. Arsitektur Teknis (Clean/Hexagonal)

graph TD    subgraph "Interface Adapters"        A[Controllers]        B[Presenters/Serializers]    end    subgraph "Application Core"        C[Use Cases / Services]        D[Input DTOs]        E[Domain Models]        F[Repositories]    end    subgraph "Infrastructure"        G[ActiveRecord Models]        H[PostgreSQL DB]        I[External APIs]    end    A --> D    D --> C    C --> F    F --> G    G --> H    C --> E    C --> B    I --> C

     Backend: Ruby on Rails akan dibangun sebagai API-only. Ini berarti backend hanya akan menyediakan endpoint-endpoint JSON, tanpa logika view. Frontend bisa berupa web (React/Vue).
     Database: PostgreSQL sebagai sumber kebenaran tunggal.
     File Storage: Menggunakan Rails Active Storage. Untuk produksi, sangat disarankan menggunakan layanan cloud storage (S3) agar tidak membebani VPS.
     Deployment: Menggunakan Docker. Coolify akan membangun image Docker dari kode Rails dan menjalankannya sebagai container.


5. Rencana Tech Stack Detail

   Bahasa & Framework:
   Ruby 3.x (sesuaikan dengan seluruh tech stack dengan contabo dan coolify juga agar compatibel)
   Ruby on Rails versi (sesuaikan dengan seluruh tech stack dengan contabo dan coolify juga agar compatibel)

   Database:
   PostgreSQL 15.x

   Autentikasi & Autorisasi:
   Gem: devise-token-auth atau doorkeeper (untuk API token-based).
   Gem: pundit (untuk autorisasi berbasis policy).

   File Upload:
   Gem: active_storage (bawaan Rails).
   Service: AWS S3 / Google Cloud Storage / DigitalOcean Spaces. (sesuaikan dengan seluruh tech stack dengan contabo dan coolify juga agar compatibel)

   API Documentation:
   Gem: rspec-rails (untuk testing), rswag (untuk generate dokumentasi OpenAPI/Swagger).

   Background Jobs (Opsional):
   Gem: sidekiq
   Service: Redis

   Deployment & Server:
   OS: Ubuntu 22.04 LTS (di Contabo)
   Containerization: Docker & Docker Compose
   Hosting Manager: Coolify.io
   Web Server: Nginx (dikelola oleh Coolify)

6. Rencana Skema Database (Awal)
   ruby
# Models & Relationships
# User (Tenant, Landlord, Admin)
# - role: :tenant, :landlord, :admin
User
has_many :properties, foreign_key: :landlord_id
has_many :bookings, foreign_key: :tenant_id
has_many :reviews

# Property
Property
belongs_to :landlord, class_name: 'User'
has_many :rooms, dependent: :destroy
has_many :photos, dependent: :destroy
has_many :reviews, dependent: :destroy
has_and_belongs_to_many :amenities # join table: amenities_properties

# Room
Room
belongs_to :property
has_many :bookings

# Amenity
Amenity
has_and_belongs_to_many :properties

# Photo
Photo
belongs_to :property
# Memiliki satu attachment gambar via Active Storage

# Booking
Booking
belongs_to :tenant, class_name: 'User'
belongs_to :room
# - status: :pending, :confirmed, :cancelled, :completed
# - start_date, end_date, total_price

# Review
Review
belongs_to :tenant, class_name: 'User'
belongs_to :property
# - rating: integer (1-5)
# - comment: text

7. Rencana Struktur API Endpoint (RESTful)

Prefix API: /api/v1

    Authentication: 
         POST /auth/sign_in -> Login
         POST /auth/sign_up -> Registrasi
         DELETE /auth/sign_out -> Logout
         GET /auth/validate_token -> Validasi token

    Properties: 
         GET /properties -> Index (dengan parameter search & filter)
         GET /properties/:id -> Show detail properti (beserta rooms dan photos)
         POST /properties -> Create (hanya Landlord)
         PUT /properties/:id -> Update (hanya Landlord pemilik)
         DELETE /properties/:id -> Destroy (hanya Landlord pemilik)

    Rooms: 
         GET /properties/:property_id/rooms -> Index kamar di sebuah properti
         POST /properties/:property_id/rooms -> Create kamar (hanya Landlord)
         PUT /rooms/:id -> Update kamar (hanya Landlord)
         DELETE /rooms/:id -> Destroy kamar (hanya Landlord)

    Bookings: 
         GET /bookings -> Index (bisa untuk Tenant melihat bookingnya, atau Landlord melihat booking di propertinya)
         POST /bookings -> Create (hanya Tenant)
         PUT /bookings/:id/confirm -> Custom action untuk konfirmasi oleh Landlord
         PUT /bookings/:id/cancel -> Custom action untuk pembatalan

    Reviews: 
         POST /properties/:property_id/reviews -> Create (hanya Tenant yang pernah booking)

    Admin Endpoints: 
         GET /admin/users
         GET /admin/properties
         ... dan seterusnya.

8. Rencana Deployment & Infrastruktur (Contabo + Coolify)

   Persiapan di Contabo:
   Sewa VPS (misal: Cloud VPS S, dengan setidaknya 4 core, 8GB RAM, 160GB SSD).
   Pilih OS Ubuntu 22.04 LTS.
   Catat IP Address VPS.
   Arahkan domain/sub-domain (misal: api.proyek-kamu.com) ke IP Address VPS tersebut melalui DNS provider.


    Setup Server & Coolify: 
         SSH ke VPS.
         Install Docker dan Docker Compose.
         Install Coolify (ikuti instruksi resmi dari coolify.io, biasanya hanya satu baris perintah).
         Setelah terinstall, akses Coolify via browser (misal: http://<IP-VPS>:8000).
         Lakukan setup awal Coolify (buat akun admin).
          

    Konfigurasi di Coolify: 
         Tambahkan Server: Tambahkan VPS Contabo sebagai "resource" di dalam Coolify.
         Setup Database:
             Buat "New Service" di Coolify.
             Pilih "PostgreSQL" dari template resmi.
             Tentukan nama database, user, dan password. Coolify akan menjalankannya sebagai container terpisah.
             Simpan kredensial database ini untuk digunakan sebagai environment variable di aplikasi Rails.
             
         Setup Aplikasi Rails:
             Buat "New Application" di Coolify.
             Hubungkan ke repository Git Anda (GitHub, GitLab, dll).
             Pilih branch yang akan di-deploy (misal: main).
             Konfigurasi Build:
                 Pilih "Dockerfile". Anda perlu membuat Dockerfile dan docker-compose.yml di root project Rails Anda.
                 Contoh Dockerfile akan dibutuhkan.
                 
             Konfigurasi Deployment:
                 Environment Variables: Tambahkan semua variabel lingkungan yang dibutuhkan:
                     RAILS_ENV=production
                     DATABASE_URL (dari database PostgreSQL yang dibuat di Coolify)
                     SECRET_KEY_BASE (hasil dari rails secret)
                     AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_BUCKET (jika pakai S3)
                     DEVISE_SECRET_KEY (jika pakai Devise)
                     
                 Port: Aplikasi Rails API biasanya berjalan di port 3000. Coolify akan menangani proxy-nya.
                 Domain: Tambahkan domain yang sudah diarahkan ke VPS (api.proyek-kamu.com). Coolify akan otomatis setup SSL.
                 
             
         Deploy: Klik "Deploy". Coolify akan pull kode, build Docker image, dan menjalankan container.
          

    CI/CD Sederhana: 
         Setiap kali Anda melakukan git push ke branch main (atau branch yang Anda konfigurasi), Coolify akan secara otomatis menjalankan proses deployment ulang.


9. Fase Pengembangan (Phased Approach)


    Fase 1: MVP (Minimum Viable Product) 
         Goal: Sistem bisa menampilkan properti dan user bisa mendaftar.
         Fitur:
             Manajemen User (registrasi, login).
             CRUD Property oleh Landlord
             API untuk menampilkan daftar dan detail properti.
             Struktur database dasar sudah terbentuk.
             
         Fokus: Model, Controller, API endpoint dasar, autentikasi.
         

    Fase 2: Fitur Pemesanan & Interaksi 
         Goal: User bisa melakukan proses pemesanan.
         Fitur:
             Upload Foto Properti (dengan Active Storage + S3).
             CRUD Room di dalam Property.
             Alur pemesanan (Booking) dari Tenant hingga konfirmasi Landlord.
             Implementasi RBAC yang lebih ketat.
             
         Fokus: Logika bisnis pemesanan, integrasi storage, keamanan API.

    Fase 3: Fitur Pelengkap & Admin 
         Goal: Sistem hampir lengkap dan siap digunakan luas.
         Fitur:
             Fitur Pencarian & Filter yang kompleks.
             Sistem Review & Rating.
             Dashboard Admin yang fungsional.
             Background Jobs untuk notifikasi email (Sidekiq + Redis).
             
         Fokus: Optimasi query, fitur advanced, pengalaman admin.


Backend Vibe Coding — Complete Guide
1) Arsitektur & Layering (Clean/Hexagonal, Use-Case Driven)

Alur utama:
Controller (interface/otorisasi) → Input/DTO (normalisasi & validasi) → Service/Use Case (bisnis murni) → Output/Presenter (mapping payload) → Model (domain/persistensi)
Controller
Cek izin, ambil params, delegasi ke Service, render via Presenter.
Tanpa logika bisnis & tanpa query berat.
Input (DTO/Validator)
Normalisasi param (coerce types, strip, default).
Validasi wajib (presence, enum, format), tolak noise.
Service (Use Case/Interactor)
Satu kasus bisnis jelas; pure logic; idempotent bila perlu.
Eager-load di sini, bukan di presenter.
Pakai helper/concern yang sudah ada (reuse).
Output (Presenter/Serializer)
Hanya mapping → bentuk payload final.
Dilarang query; bebas dari side effect.
Model (Domain/Repository)
Aturan domain, asosiasi, scope, validasi.
Hindari logika aplikasi di sini (tetap fokus domain).
Slogan: “Controller tipis, Service fokus, Presenter bersih, Model domain-only.”

2) RuboCop & Gaya Kode (Opsional tapi direkomendasikan)

Cyclomatic complexity ≤ 7 per method.
Optional parameters ≤ 3 per method.
Line length ≤ 83 kolom.
Metode pendek, guard-clauses > nested if, pisahkan fungsi besar.
Kalau terpaksa langgar (opsional), beri alasan jelas di PR.

3) Prinsip Inti

DRY: Satu sumber kebenaran. Taruh konstanta/lookup di concern, dipakai service & presenter.
KISS: Pilih solusi paling sederhana yang bekerja. Hindari abstraksi dini.
YAGNI: Jangan bangun fitur/kolom/endpoint “jaga-jaga” tanpa PRD/AC.
Reuse over Reinvent: Cari helper/scope/service/concern yang sudah ada sebelum bikin baru.
Rule of Three: refactor ke shared code setelah pola duplikasi muncul ≥3 kali.

4) Data Access & Performa

Presenter tanpa query. Semua preload/eager-load di Service.
Cegah N+1: gunakan includes(...) saat butuh akses relasi berulang.
Scope yang filter boleh join, tapi eager-load juga bila relasi dipakai di loop.

5) Testing — Kebiasaan Baik

Tulis spec di layer yang tepat (model/service/request/presenter serializer bila perlu).
Re-run spec sensitif setiap part: N+1, scheduler/job, admin endpoints.
Jagalah test non-fitur (stabilkan dengan perbaikan minimal “quality-of-life” bila kebawa).
Fokus AC saat menulis test; hindari over-testing implementasi internal.

6) DTO/Payload Hygiene

Normalisasi input (typo type, enum, default) di Input/DTO.
Jangan bocorkan internal config key di output (filter di Presenter).
Urutan & fallback ditentukan sekali (service/concern), presenter hanya memetakan.

