# linux-apache-server

Minimal Flask application deployed on **Ubuntu WSL** using **Apache2 (`2.4.66`) + `mod_wsgi`** to understand the **Linux Filesystem Hierarchy Standard (FHS)**, Apache configuration layout, symlinks, port conflicts, and runtime logs.

---

## Architecture & Request Flow

```text
Client (curl 127.0.0.1 / Windows Chrome ::1)
   │
   ▼  HTTP :8081  (avoids Nginx on :80 and Jenkins on :8080)
Apache2 (/usr/sbin/apache2)
   │  reads /etc/apache2/ports.conf
   │  reads /etc/apache2/sites-enabled/apache_demo.conf  (symlink)
   │  loads mod_wsgi via /etc/apache2/mods-enabled/wsgi.*
   ▼
WSGIDaemonProcess (python-home=/var/www/apache_demo/venv)
   │
   ▼
/var/www/apache_demo/wsgi.py  ──►  imports `app as application`
   │
   ▼
/var/www/apache_demo/app.py   ──►  "Hello from Apache + mod_wsgi on Ubuntu FHS!"
```

---

## Linux FHS Paths Encountered

| FHS Path | Type | Purpose in This Setup |
| :--- | :--- | :--- |
| `/usr/sbin/apache2` | Binary | The Apache HTTP server executable managed by `systemd`. |
| `/usr/lib/systemd/system/apache2.service` | Unit file | `systemd` service definition for starting/reloading Apache. |
| `/etc/apache2/apache2.conf` | Config | Main Apache config that includes `ports.conf`, `mods-enabled/`, and `sites-enabled/`. |
| `/etc/apache2/ports.conf` | Config | Global listening port config (changed from `Listen 80` → `8080` → **`8081`**). |
| `/etc/apache2/mods-available/` & `mods-enabled/` | Config / Symlinks | Stores available Apache modules and active symlinks (`wsgi_module (shared)`). |
| `/etc/apache2/sites-available/apache_demo.conf` | Config | Dormant VirtualHost blueprint for this Flask app on port `8081`. |
| `/etc/apache2/sites-enabled/apache_demo.conf` | Symlink | Active link pointing to `../sites-available/apache_demo.conf`. |
| `/var/www/html/index.html` | Static file | Default Apache2 Ubuntu welcome page (served before enabling our site). |
| `/var/www/apache_demo/` | App directory | Holds `app.py`, `wsgi.py`, `.gitignore`, and `venv/` (owned by `jarvis:jarvis`, `drwxr-xr-x`). |
| `/var/log/apache2/apache_demo_access.log` | Log | HTTP access log mapped via `${APACHE_LOG_DIR}` (tracks `curl` and Chrome requests). |
| `/var/log/apache2/apache_demo_error.log` | Log | Runtime error log (`0` bytes when healthy). |

---

## Issues Encountered & Fixes

### 1. Port `80` Already in Use (Nginx Conflict)
On initial install, Apache failed to start automatically:
```text
(98)Address already in use: AH00072: make_sock: could not bind to address [::]:80
(98)Address already in use: AH00072: make_sock: could not bind to address 0.0.0.0:80
```
**Cause:** Nginx was already bound to port `80` on Ubuntu WSL.  
**Fix:** Updated `/etc/apache2/ports.conf` away from port `80` using `sed -i`.

### 2. Port `8080` Already in Use (Jenkins on Windows)
After moving Apache to `8080`, Jenkins was already occupying port `8080` on Windows.  
**Fix:** Moved Apache to port **`8081`** in both `/etc/apache2/ports.conf` and `/etc/apache2/sites-available/apache_demo.conf`:
```bash
sudo sed -i 's/Listen 8080/Listen 8081/' /etc/apache2/ports.conf
grep Listen /etc/apache2/ports.conf
sudo systemctl restart apache2
curl -I http://localhost:8081
```
*(Note: `curl -I` sends an HTTP `HEAD` request to check only headers like `HTTP/1.1 200 OK` and `Server: Apache/2.4.66 (Ubuntu)` without dumping the full HTML body.)*

---

## Configuration & Files

### `/var/www/apache_demo/app.py`
```python
from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello from Apache + mod_wsgi on Ubuntu FHS!"
```

### `/var/www/apache_demo/wsgi.py`
Apache's `mod_wsgi` looks for an object named `application` by default:
```python
import sys
sys.path.insert(0, "/var/www/apache_demo")
from app import app as application
```
Verified with:
```bash
python3 -c "import wsgi; print(wsgi.application)"
# Output: <Flask 'app'>
```

### `/etc/apache2/sites-available/apache_demo.conf`
```apache
<VirtualHost *:8081>
    ServerName localhost

    WSGIDaemonProcess apache_demo python-home=/var/www/apache_demo/venv python-path=/var/www/apache_demo
    WSGIProcessGroup apache_demo
    WSGIScriptAlias / /var/www/apache_demo/wsgi.py

    <Directory /var/www/apache_demo>
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/apache_demo_error.log
    CustomLog ${APACHE_LOG_DIR}/apache_demo_access.log combined
</VirtualHost>
```

---

## Enabling the Site & Symlinks

```bash
sudo a2ensite apache_demo.conf
sudo a2dissite 000-default.conf
sudo apache2ctl configtest      # Syntax OK
sudo systemctl reload apache2
```

Verify active symlink in `/etc/apache2/sites-enabled/`:
```bash
ls -l /etc/apache2/sites-enabled/
# lrwxrwxrwx 1 root root 35 apache_demo.conf -> ../sites-available/apache_demo.conf
```

---

## Verification & Log Inspection

```bash
curl http://127.0.0.1:8081
# Hello from Apache + mod_wsgi on Ubuntu FHS!

ls -lh /var/log/apache2/
tail -n 10 /var/log/apache2/apache_demo_access.log
tail -n 10 /var/log/apache2/apache_demo_error.log
```

Sample confirmed entries in `/var/log/apache2/apache_demo_access.log`:
- `127.0.0.1 ... "GET / HTTP/1.1" 200 ... "curl/8.18.0"` (IPv4 CLI check)
- `::1 ... "GET / HTTP/1.1" 200 ... "Mozilla/5.0 ... Chrome/159.0.0.0"` (IPv6 Windows browser check)
- `::1 ... "GET /favicon.ico HTTP/1.1" 404` (expected—no favicon configured)

---

## Useful Maintenance Commands

| Action | Command |
| :--- | :--- |
| Check active `mod_wsgi` module | `apache2ctl -M \| grep wsgi` |
| Validate Apache config syntax | `sudo apache2ctl configtest` |
| Reload Python app after editing `app.py` | `touch /var/www/apache_demo/wsgi.py` |
| Check Apache service status | `sudo systemctl status apache2 --no-pager` |
| Watch live access logs | `tail -f /var/log/apache2/apache_demo_access.log` |
