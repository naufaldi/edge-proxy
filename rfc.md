# Tujuan

- Pasang **Caddy edge proxy global** (satu saja) + **Watchtower global**.
- Rapikan semua aplikasi: **tidak ada `ports:`** selain 80/443 di Caddy.
- Setiap app HTTP gabung ke network `edge`; database hanya di network privat app.
- Hasil akhir: `docker ps` menampilkan **hanya Caddy** yang publish 80/443.

---

# Struktur Folder (di VPS)

```
/projects
  ├─ edge-proxy/           # Caddy + socket-proxy + watchtower
  ├─ guestbook/            # compose + secrets + volumes
  └─ image-extract/
  # (opsional) viralkan-app/

```

📒 **Catatan**: Docker tidak peduli struktur folder, ini hanya demi kerapian operasional.

---

# PREP — DNS & Firewall

1. **DNS**: arahkan `dev.faldi.xyz` & `image.faldi.xyz` → IP VPS (A/AAAA record).
2. **Firewall**: buka `80/tcp` dan `443/tcp`, tutup yang lain.
3. Pastikan tidak ada service lain publish `80`/`443`.
    
    ```bash
    docker ps --format 'table {{.Names}}\t{{.Ports}}'
    
    ```
    
    📒 `{{.Names}}` & `{{.Ports}}` = kolom nama & port container (Go template Docker CLI). Output harus **tidak** ada selain Caddy yang pegang 80/443.
    

---

# Bagian A — Buat Repo Edge Proxy (di lokal, lalu push)

1. **Inisialisasi repo** (lokal):

```bash
mkdir -p edge-proxy && cd edge-proxy
echo "# edge-proxy" > README.md
echo "# Ignore local env & secrets" > .gitignore
echo ".env" >> .gitignore

```

📒 `.gitignore` = daftar file yang tidak akan di-commit.

1. **Compose (Aman)** — `docker-compose.yml`:

```yaml
version: "3.8"

services:
  socket-proxy:
    image: tecnativa/docker-socket-proxy
    environment:
      CONTAINERS: 1
      NETWORKS: 1
      SERVICES: 1
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks: [edge]

  caddy:
    image: lucaslorentz/caddy-docker-proxy:2.8-alpine
    environment:
      - DOCKER_HOST=tcp://socket-proxy:2375
      - CADDY_INGRESS_NETWORKS=edge
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - caddy_data:/data
      - caddy_config:/config
    networks: [edge]
    depends_on: [socket-proxy]

  watchtower:
    image: containrrr/watchtower
    command:
      - --label-enable
      - --rolling-restart
      - --cleanup
      - --schedule
      - "0 0 3 * * *"
    environment:
      - DOCKER_HOST=tcp://socket-proxy:2375
    networks: [edge]
    depends_on: [socket-proxy]

volumes:
  caddy_data: {}
  caddy_config: {}

networks:
  edge:
    external: true

```

📒 **Penjelasan**:

- **`socket-proxy`** = gateway aman ke Docker API; servis lain bicara ke `tcp://socket-proxy:2375`.
- **`caddy`** = reverse proxy otomatis, ambil sertifikat Let’s Encrypt; hanya dia yang publish 80/443.
- **`watchtower`** = auto-update **hanya** container berlabel `com.centurylinklabs.watchtower.enable=true`.
- **`CADDY_INGRESS_NETWORKS=edge`** = Caddy hanya reverse-proxy ke container di network `edge`.
- **`-schedule`** = cron: update jam 03:00 tiap hari.
1. Commit & Push:

```bash
git init
git add .
git commit -m "edge-proxy: caddy + socket-proxy + watchtower"
git remote add origin <URL-repo-kamu>
git push -u origin main

```

📒 `git push -u` = set upstream branch.

---

# Bagian B — Deploy Edge Proxy (di VPS)

1. Clone repo:

```bash
mkdir -p /projects && cd /projects
git clone <URL-repo-edge-proxy> edge-proxy
cd edge-proxy

```

1. Buat network global `edge`:

```bash
docker network ls | grep -w edge || docker network create edge

```

1. Pastikan tidak ada service lain di 80/443.
2. Jalankan edge-proxy:

```bash
docker compose up -d
docker logs -f edge-proxy-caddy-1

```

1. Uji akses:

```bash
curl -I https://dev.faldi.xyz
curl -I https://image.faldi.xyz

```

---

# Bagian C — Refactor & Deploy Aplikasi (Compose)

**Prinsip umum:**

- Tidak ada `ports:` pada service HTTP/DB.
- Semua service HTTP join `edge` + network privat.
- DB hanya join network privat.
- Tambahkan label Caddy ke service HTTP.

(Contoh detail untuk guestbook, image-extract, dan viralkan-app seperti versi sebelumnya.)

---

# Bagian D — Verifikasi & Audit

1. **Port audit**:

```bash
docker ps --format 'table {{.Names}}\t{{.Ports}}'

```

1. **HTTP check**:

```bash
curl -I https://dev.faldi.xyz
curl -I https://image.faldi.xyz

```

1. **Network check**:

```bash
docker network inspect edge | grep -E 'Name|Containers' -n

```

1. **Watchtower scope**:

```bash
docker logs -f edge-proxy-watchtower-1

```

---

# Troubleshooting Cepat

- TLS error: cek DNS, port 80/443, proxy lain.
- 404: cek label Caddy & network `edge`.
- Port random terbuka: ada `ports:` di compose.
- `deploy.replicas` tidak jalan di Compose: gunakan `-scale`.
- DB terbuka: hapus `ports:`/`expose:`.

---

# Glosarium (📒)

- **Edge proxy**: reverse proxy tunggal di 80/443.
- **Caddy Docker Proxy**: Caddy yang baca label Docker.
- **Watchtower**: auto-update container berlabel.
- **docker-socket-proxy**: proxy aman untuk Docker API.
- **Network `edge`**: network eksternal bersama.
- **Network privat**: network khusus app + DB.
- **Label `caddy.*`**: aturan routing Caddy.
- **`-scale`**: tambah replika service di Compose.
- **ACME/Let’s Encrypt**: protokol otomatis sertifikat TLS.