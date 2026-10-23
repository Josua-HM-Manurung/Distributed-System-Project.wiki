# 🦍 Kong API Gateway Setup

Panduan konfigurasi Kong sebagai API Gateway untuk routing ke microservice.

---

## Prasyarat

- Ubuntu 22.04
- Docker sudah terinstall

---

## 1. Clone Repository

```bash
git clone https://github.com/Josua-HM-Manurung/Distributed-System-Project.git
cd Distributed-System-Project
```

---

## 2. Jalankan Kong dengan Docker

```bash
sudo docker run -d --name kong \
  -e KONG_DATABASE=off \
  -e KONG_DECLARATIVE_CONFIG=/kong/kong.yml \
  -e KONG_PROXY_ACCESS_LOG=/dev/stdout \
  -e KONG_ADMIN_LISTEN=0.0.0.0:8001 \
  -v $(pwd)/kong.yml:/kong/kong.yml \
  -p 8000:8000 \
  -p 8001:8001 \
  kong:latest
```

---

## 3. Verifikasi Kong Berjalan

```bash
# Cek status Kong
curl http://localhost:8001/status

# Test routing ke setiap service
curl http://localhost:8000/api/users
curl http://localhost:8000/api/tickets
curl http://localhost:8000/api/bookings
curl http://localhost:8000/api/payments
```

---

## 4. Tabel Routing

| Route | Diteruskan ke | Port |
|---|---|---|
| `/api/users` | user-service | 3001 |
| `/api/tickets` | ticket-service | 3003 |
| `/api/bookings` | booking-service | 3002 |
| `/api/payments` | payment-service | 3004 |

---

## 5. Restart Kong

```bash
sudo docker restart kong
sudo docker logs kong  # lihat log
```