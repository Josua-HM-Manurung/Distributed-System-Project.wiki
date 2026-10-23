# ⚙️ Microservice Setup

Panduan setup dan menjalankan semua microservice CineVerse.

---

## Prasyarat

- Node.js v18+
- PM2
- MongoDB Cluster sudah berjalan

---

## 1. Install Node.js & PM2

```bash
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install nodejs -y
sudo npm install -g pm2

# Verifikasi
node --version
pm2 --version
```

---

## 2. Clone Repository

```bash
git clone https://github.com/Josua-HM-Manurung/Distributed-System-Project.git
cd Distributed-System-Project/microservice
```

---

## 3. Install Dependencies

```bash
for service in user-service booking-service ticket-service payment-service; do
  echo "Installing $service..."
  cd $service && npm install && cd ..
done
```

---

## 4. Setup File .env

```bash
cp user-service/.env.example user-service/.env
cp booking-service/.env.example booking-service/.env
cp ticket-service/.env.example ticket-service/.env
cp payment-service/.env.example payment-service/.env
```

Edit setiap `.env` dan sesuaikan:

```bash
nano user-service/.env
```

Ganti:
- `HOST` → IP VM MongoDB (contoh: `172.26.120.18`)
- `PASSWORD` → password database masing-masing service

---

## 5. Jalankan Semua Service

```bash
pm2 start user-service/index.js --name user-service
pm2 start booking-service/index.js --name booking-service
pm2 start ticket-service/index.js --name ticket-service
pm2 start payment-service/index.js --name payment-service

# Simpan konfigurasi PM2
pm2 save
pm2 startup
```

---

## 6. Verifikasi

```bash
pm2 list
```

Output yang diharapkan:
```
┌────┬──────────────────┬─────────┬───────────┐
│ id │ name             │ mode    │ status    │
├────┼──────────────────┼─────────┼───────────┤
│ 0  │ user-service     │ fork    │ online    │
│ 1  │ booking-service  │ fork    │ online    │
│ 2  │ ticket-service   │ fork    │ online    │
│ 3  │ payment-service  │ fork    │ online    │
└────┴──────────────────┴─────────┴───────────┘
```

---

## 7. Perintah PM2 yang Berguna

```bash
pm2 list                    # lihat semua service
pm2 logs                    # lihat log semua service
pm2 logs user-service       # lihat log service tertentu
pm2 restart all             # restart semua service
pm2 stop all                # stop semua service
pm2 monit                   # dashboard CPU & memory real-time
```