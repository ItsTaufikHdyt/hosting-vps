# Panduan Hosting Laravel + Filament di VPS (Debian)

**Target:** Debian/Ubuntu minimal, Nginx + PHP-FPM 8.2, MySQL/MariaDB, Let’s Encrypt, Filament Admin siap pakai (production).

---

## 0) Setting Domain

**DNS yang harus ada:**  
Di panel domain:
- `A wrongshock.biz.id` → `IP_VPS_KAMU`
- *(opsional)* `A www` → `IP_VPS_KAMU`

A record `@` → IP VPS  
*(opsional)* A record `www` → IP VPS  
Kalau pakai Cloudflare, untuk sementara grey cloud (proxy off) dulu.

---

## 1) Instal Nginx

```bash
sudo apt update && sudo apt -y upgrade
sudo apt -y install nginx gnupg2 ca-certificates lsb-release software-properties-common unzip
sudo systemctl enable --now nginx
```

---

## 2) Instal PHP 8.2 + ekstensi

```bash
sudo apt -y install php8.2-fpm php8.2-cli php8.2-mbstring php8.2-xml php8.2-curl \
               php8.2-bcmath php8.2-intl php8.2-zip php8.2-gd php8.2-mysql
sudo systemctl enable --now php8.2-fpm
php -v
```

*Tuning FPM (opsional):*  
Edit `/etc/php/8.2/fpm/pool.d/www.conf` → sesuaikan `pm`, `pm.max_children` sesuai RAM.  
Restart:  
```bash
sudo systemctl restart php8.2-fpm
```

---

## 3) Instal MySQL/MariaDB

**Opsi MySQL:**
```bash
sudo apt -y install mysql-server
sudo mysql_secure_installation
```

**Atau MariaDB:**
```bash
sudo apt -y install mariadb-server
sudo mysql_secure_installation
```

**Buat DB & User:**
```bash
sudo mysql -u root -e "
CREATE DATABASE wrongshock CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wrongshock_user'@'localhost' IDENTIFIED BY 'ganti_password_kuat';
GRANT ALL PRIVILEGES ON wrongshock.* TO 'wrongshock_user'@'localhost';
FLUSH PRIVILEGES;"
```

---

## 4) Composer (global)

```bash
php -r "copy('https://getcomposer.org/installer','composer-setup.php');"
php composer-setup.php --install-dir=/usr/local/bin --filename=composer
php -v && composer -V
```

---

## 5) Deploy Project

```bash
sudo mkdir -p /var/www/html/wrongshock
sudo chown -R $USER:$USER /var/www/html/wrongshock
cd /var/www/html/wrongshock
```

**Jika dari Git:**
```bash
git clone <repo_kamu> .   # (titik)
# atau upload via SFTP, lalu:
```

```bash
composer install --no-dev --optimize-autoloader
cp .env.example .env   # bila belum ada .env
php artisan key:generate
```

**Isi .env (contoh):**
```env
APP_NAME=Wrongshock
APP_ENV=production
APP_DEBUG=false
APP_URL=https://wrongshock.biz.id
ASSET_URL=${APP_URL}

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=wrongshock
DB_USERNAME=wrongshock_user
DB_PASSWORD=ganti_password_kuat

# Filament (sesuaikan)
FILAMENT_PATH=/admin

# Production cookies/URL di HTTPS
SESSION_SECURE_COOKIE=true
```

**Migrasi & symlink storage:**
```bash
php artisan migrate --force
# php artisan db:seed --force   # bila ada seeder
php artisan storage:link
```

**Permission (aman untuk Laravel):**
```bash
sudo chown -R www-data:www-data /var/www/html/wrongshock
sudo find /var/www/html/wrongshock -type f -exec chmod 0644 {} \;
sudo find /var/www/html/wrongshock -type d -exec chmod 0755 {} \;
sudo chmod -R ug+rwx storage bootstrap/cache
```

---

## 6) Konfigurasi Nginx (server block)

**Buat file site:**
```bash
sudo nano /etc/nginx/sites-available/wrongshock
```

**Isi:**
```nginx
server {
    listen 80;
    server_name wrongshock.biz.id www.wrongshock.biz.id;

    root /var/www/html/wrongshock/public;
    index index.php index.html;

    client_max_body_size 100M;

    # Front controller Laravel
    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    # PHP-FPM
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
        fastcgi_read_timeout 3600;
    }

    # EXCEPTION untuk Livewire – letakkan SEBELUM blok statik
    location ^~ /livewire/ {
        try_files $uri /index.php?$query_string;
    }

    # Cache statik
    location ~* \.(?:css|js|jpg|jpeg|gif|png|svg|ico|webp|woff2?)$ {
        expires 30d;
        add_header Cache-Control "public, max-age=2592000, immutable";
        try_files $uri =404;
        access_log off;
    }

    # Lindungi file sensitif
    location ~ /\.(?!well-known) { deny all; }
    location ~* /(vendor|storage|resources)/ { deny all; }

    # Header keamanan dasar
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
}
```

**Aktifkan & tes:**
```bash
sudo ln -s /etc/nginx/sites-available/wrongshock /etc/nginx/sites-enabled/wrongshock
sudo nginx -t
sudo systemctl reload nginx
```

---

## 7) HTTPS otomatis (Let’s Encrypt)

```bash
sudo apt -y install certbot python3-certbot-nginx
sudo certbot --nginx -d wrongshock.biz.id -d www.wrongshock.biz.id --redirect -m admin@wrongshock.biz.id --agree-tos -n
```

**Cek auto-renew:**
```bash
systemctl status certbot.timer
sudo certbot renew --dry-run
```

*Catatan: Jika menggunakan Cloudflare, pastikan DNS grey cloud (proxy off) saat issuance. Setelah sertifikat aktif, boleh kembali orange cloud bila perlu, atau gunakan HTTP-01 pass-through.*

---

## 8) Optimasi Laravel (Production)

```bash
cd /var/www/html/wrongshock
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Filament (sesuaikan versi)
php artisan filament:install --no-interaction  # jika belum
# php artisan filament:assets                  # jika perlu publish asset
```

Setelah update kode: jalankan `php artisan optimize` atau clear cache (`php artisan optimize:clear`) lalu ulangi langkah cache di atas.

---

## 9) Firewall (UFW)

```bash
sudo apt -y install ufw
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'   # buka 80 & 443
sudo ufw enable
sudo ufw status
```

---

## 10) (Opsional) Supervisor untuk Queue / Horizon

```bash
sudo apt -y install supervisor
sudo nano /etc/supervisor/conf.d/laravel-worker.conf
```

**Contoh isi:**
```ini
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/html/wrongshock/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/log/supervisor/laravel-worker.log
```

**Aktifkan:**
```bash
sudo supervisorctl reread
sudo supervisorctl update
sudo supervisorctl status
```

---

## 11) Cron (Scheduler Laravel)

```bash
sudo crontab -u www-data -e
```

**Tambah baris:**
```
* * * * * php /var/www/html/wrongshock/artisan schedule:run >> /dev/null 2>&1
```

---

## 12) Checklist Filament (umum)

- APP_URL sudah HTTPS & domain final.
- SESSION_SECURE_COOKIE=true (wajib untuk HTTPS).
- FILAMENT_PATH=/admin (atau custom) konsisten dengan rute.
- php artisan storage:link agar upload tampil.
- Pastikan asset Filament/Livewire tidak 404 (lihat “Troubleshooting” di bawah).
- Jika di balik reverse proxy/CDN, atur Trusted Proxies (Laravel) sesuai IP proxy.

---

## 13) Troubleshooting Umum

### A. Nginx test gagal karena sertifikat tidak ada (BIO_new_file failed)

**Penyebab:** file Let’s Encrypt belum terbit/berbeda jalur.  
**Solusi:** jalankan ulang `certbot --nginx ...`, pastikan DNS mengarah langsung (grey cloud), lalu `sudo nginx -t && sudo systemctl reload nginx`.

### B. Livewire/Filament assets 404 (mis. livewire.js:1 404)

Pastikan blok:
```nginx
location ^~ /livewire/ {
    try_files $uri /index.php?$query_string;
}
```
berada sebelum blok cache statik.

Cek APP_URL benar, tidak mixed content.

Jika perlu, publish/refresh asset:
```bash
php artisan filament:install --no-interaction
# atau
php artisan filament:assets
php artisan optimize:clear && php artisan optimize
```

### C. Filament login POST tidak diterima / field password tidak hidden

Biasanya karena asset/JS Filament/Livewire tidak termuat atau cache rusak.

Pastikan HTTPS & APP_URL benar, clear cache:
```bash
php artisan optimize:clear
php artisan view:clear
php artisan route:clear
php artisan config:clear
```

Pastikan tidak ada rule Nginx yang memblokir POST ke `/admin/login`.

Cek konsol browser untuk 404/blocked/mixed content.

### D. Blank page/500

Cek log: `storage/logs/laravel.log`.

Pastikan permission `storage` & `bootstrap/cache` sudah writeable oleh www-data.

Restart layanan:
```bash
sudo systemctl restart php8.2-fpm nginx
```

### E. Upload gagal > 2MB

Tingkatkan batas upload:

- Nginx: `client_max_body_size 100M;`
- PHP: edit `/etc/php/8.2/fpm/php.ini` → `upload_max_filesize`, `post_max_size`, lalu `sudo systemctl restart php8.2-fpm`.

### F. Di belakang Cloudflare

Saat issuance, grey cloud.

Setelah HTTPS aktif, bila ingin orange cloud, pastikan header `X-Forwarded-Proto` dikenali oleh Laravel (TrustedProxy) agar tidak loop/redirect.

---

## 14) Perintah Ringkas Pasca Update Kode

```bash
cd /var/www/html/wrongshock
git pull origin main   # jika pakai git
composer install --no-dev --optimize-autoloader
php artisan migrate --force       # bila ada migrasi
php artisan optimize
sudo systemctl reload nginx
sudo systemctl restart php8.2-fpm
```

---

## 15) Keamanan Minimal

- Nonaktifkan APP_DEBUG di production.
- Gunakan user DB khusus + password kuat.
- Batasi port (UFW) → hanya 22, 80, 443.
- Rutin `apt update && apt upgrade`.
- Simpan `.env` di server saja, jangan commit.

---

**Selesai 🎉 — Filament admin seharusnya bisa diakses di:**

[https://wrongshock.biz.id/admin](https://wrongshock.biz.id/admin)

---

Jika ada error spesifik di servermu, kasih log/kode errornya — kita bedah bareng.