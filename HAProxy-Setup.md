# ⚖️ HAProxy Load Balancer Setup

Panduan konfigurasi HAProxy untuk mendistribusikan traffic ke 2 Kong API Gateway.

---

## Prasyarat

- Ubuntu 22.04
- 2 VM Kong API Gateway sudah berjalan

---

## 1. Install HAProxy

```bash
sudo apt update
sudo apt install haproxy -y
haproxy -v
```

---

## 2. Clone & Copy Config

```bash
git clone https://github.com/Josua-HM-Manurung/Distributed-System-Project.git
sudo cp Distributed-System-Project/haproxy.cfg /etc/haproxy/haproxy.cfg
```

---

## 3. Sesuaikan IP Kong Gateway

```bash
sudo nano /etc/haproxy/haproxy.cfg
```

Ganti:
```
server kong1 IP_KONG_1:8000 check inter 5s fall 3 rise 2
server kong2 IP_KONG_2:8000 check inter 5s fall 3 rise 2
```

---

## 4. Penjelasan Health Check

```
inter 5s  →  cek kesehatan server setiap 5 detik
fall 3    →  server DOWN setelah 3x gagal (15 detik)
rise 2    →  server UP setelah 2x berhasil (10 detik)
```

---

## 5. Jalankan HAProxy

```bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl restart haproxy
sudo systemctl enable haproxy
sudo systemctl status haproxy
```

---

## 6. Testing Load Balancer

```bash
for i in {1..10}; do
  curl -s -o /dev/null -w "Request $i → HTTP %{http_code}\n" \
    http://IP_HAPROXY/api/tickets
done
```

---

## 7. Testing Failover

```bash
# Matikan kong1
sudo systemctl stop kong

# Sistem tetap berjalan via kong2
curl http://IP_HAPROXY/api/tickets
```