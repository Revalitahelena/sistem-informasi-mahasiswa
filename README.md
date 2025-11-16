🐳 MongoDB + Mongo Express dengan Docker

Proyek ini berisi konfigurasi Docker Compose untuk menjalankan MongoDB dan Mongo Express (GUI web) menggunakan container Docker.
Tujuan proyek ini adalah mempermudah instalasi dan pengelolaan database MongoDB tanpa konfigurasi yang rumit.

📁 Struktur Proyek
mongo-docker-praktik/
│
└── docker-compose.yml
└── README.md

🚀 Cara Menjalankan
1️⃣ Pastikan Docker Desktop aktif

Sebelum memulai, buka aplikasi Docker Desktop dan pastikan statusnya Running.

2️⃣ Jalankan Docker Compose

Masuk ke folder proyek, lalu jalankan:

docker compose up -d


Proses ini akan:

Mengunduh image mongo dan mongo-express

Membuat dan menjalankan 2 container

Membuat network internal mongo_network

Membuat volume mongo-data untuk penyimpanan data

🌐 Akses Mongo Express

Setelah container berjalan, buka browser dan akses:

http://localhost:8081

Login Mongo Express:

Username: admin

Password: password

Mongo Express adalah GUI untuk mengelola database MongoDB secara visual.

🔧 Konfigurasi pada docker-compose.yml

File docker-compose.yml berisi dua service:

1. MongoDB

Port: 27017

Username: admin

Password: password

Volume untuk menyimpan data: mongo-data

2. Mongo Express

Port: 8081

Menghubungkan GUI ke MongoDB

🗃️ Perintah Docker yang Berguna
🔍 Cek container yang berjalan
docker ps

🛑 Mematikan container
docker compose down

❌ Hentikan + hapus data (reset total)
docker compose down -v

▶️ Menyalakan kembali container
docker compose start

⏸️ Menghentikan sementara
docker compose stop

📦 Penyimpanan Data

Data MongoDB akan disimpan di volume:

mongo-docker-praktik_mongo-data


Volume ini tetap ada meskipun container dimatikan, sehingga data tidak hilang.

📝 Catatan

Jangan mengubah port 8081 atau 27017 kecuali memang diperlukan.

Jika Mongo Express tidak bisa diakses, pastikan Docker Desktop sedang berjalan.

Jika ingin mulai ulang dari awal (hapus semua database), gunakan:

docker compose down -v