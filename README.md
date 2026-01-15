# Jenkins v2.479.2 dengan Docker

Setup Jenkins versi 2.479.2 dengan Blue Ocean plugin dan Docker-in-Docker support.

## Fitur

- Jenkins v2.479.2 dengan JDK 21
- Blue Ocean plugin v1.27.9
- Docker Workflow plugin
- Docker-in-Docker (DinD) untuk menjalankan Docker commands di dalam Jenkins

## Cara Penggunaan

### Menjalankan Jenkins

```bash
# Build dan jalankan semua services
docker-compose up -d

# Atau build ulang jika ada perubahan Dockerfile
docker-compose up -d --build
```

### Melihat Initial Admin Password

```bash
# Tunggu beberapa saat hingga Jenkins siap, lalu jalankan:
docker exec jenkins-blueocean cat /var/jenkins_home/secrets/initialAdminPassword
```

### Mengakses Jenkins

- **Jenkins UI**: http://localhost:9487
- **Blue Ocean**: http://localhost:9487/blue

### Menghentikan Jenkins

```bash
# Stop semua services
docker-compose down

# Stop dan hapus volumes (HATI-HATI: data akan hilang!)
docker-compose down -v
```

### Melihat Logs

```bash
# Logs Jenkins
docker-compose logs -f jenkins

# Logs Docker-in-Docker
docker-compose logs -f docker
```

## Struktur

```
.
├── Dockerfile          # Custom Jenkins image dengan Docker CLI
├── docker-compose.yml  # Orchestration untuk Jenkins + DinD
├── proses.md          # Dokumentasi proses manual (referensi)
└── README.md          # Dokumentasi ini
```

## Port yang Digunakan

| Port  | Deskripsi                          |
|-------|-----------------------------------|
| 9487  | Jenkins Web UI                    |
| 50055 | Jenkins Agent (JNLP)              |
| 2387  | Docker daemon (TLS)               |
| 3847  | Reserved untuk aplikasi           |
| 5847  | Reserved untuk Docker registry    |

## Troubleshooting

### Jenkins tidak bisa connect ke Docker

Pastikan service `docker` sudah running:
```bash
docker-compose ps
```

### Permission denied saat build

Pastikan Docker daemon running dan user memiliki akses ke Docker socket.
