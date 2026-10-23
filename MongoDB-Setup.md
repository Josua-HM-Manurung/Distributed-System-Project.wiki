# 🍃 MongoDB Replica Set Setup

Panduan lengkap mengatur MongoDB Replica Set dengan Docker untuk sistem CineVerse.

---

## Prasyarat

- Ubuntu 22.04
- RAM minimal 2GB
- Docker & Docker Compose

---

## 1. Install Docker

```bash
sudo apt update
sudo apt install docker.io docker-compose -y
sudo systemctl enable docker
sudo systemctl start docker
```

---

## 2. Clone Repository

```bash
git clone https://github.com/Josua-HM-Manurung/Distributed-System-Project.git
cd Distributed-System-Project/mongodb
```

---

## 3. Jalankan MongoDB Cluster

```bash
sudo docker-compose up -d
sudo docker ps
```

---

## 4. Inisialisasi Replica Set

```bash
sudo docker exec -it mongo1 mongosh -u admin -p adminpassword \
  --authenticationDatabase admin --eval "
rs.initiate({
  _id: 'rs0',
  members: [
    { _id: 0, host: 'mongo1:27017', priority: 3 },
    { _id: 1, host: 'mongo2:27017', priority: 2 },
    { _id: 2, host: 'mongo3:27017', priority: 1 }
  ]
})"
```

---

## 5. Verifikasi

```bash
sudo docker exec -it mongo1 mongosh -u admin -p adminpassword \
  --authenticationDatabase admin --eval "
  rs.status().members.forEach(m => {
    print('Host   :', m.name)
    print('State  :', m.stateStr)
    print('Health :', m.health === 1 ? 'ONLINE' : 'OFFLINE')
    print('---')
  })"
```

---

## 6. Tambahkan /etc/hosts di VM Microservice

```bash
echo "IP_VM_MONGODB mongo1 mongo2 mongo3" | sudo tee -a /etc/hosts
ping -c 2 mongo1
```

---

## 7. Testing Failover

```bash
# Matikan primary
sudo docker stop mongo1

# Cek primary baru
sudo docker exec -it mongo2 mongosh -u admin -p adminpassword \
  --authenticationDatabase admin --eval "rs.isMaster().primary"

# Hidupkan kembali
sudo docker start mongo1
```