# Proyecto 17 — Infraestructura de Noticias con CDN Simulado
## Documento 2: NGINX Proxy Inverso + Servidor de Aplicaciones + Fail2ban

---

## VM1 — Proxy Inverso NGINX + Fail2ban (`192.168.43.10`)

---

### 1. Instalación de NGINX

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl start nginx
```

---

### 2. Estructura de Directorios del Proxy

```bash
sudo mkdir -p /etc/nginx/sites-available
sudo mkdir -p /etc/nginx/sites-enabled
sudo mkdir -p /var/log/nginx
```

---

### 3. Configuración Principal del Proxy Inverso

Crear el archivo de configuración del portal de noticias:

```bash
sudo nano /etc/nginx/sites-available/noticias.conf
```

Contenido:

```nginx
# ============================================================
# Upstream: Servidor de Aplicaciones (dinámico) — VM2
# ============================================================
upstream app_backend {
    server 192.168.43.20:5000;
    keepalive 32;
}

# ============================================================
# Upstream: Servidor Cache (estático) — VM3
# ============================================================
upstream cache_backend {
    server 192.168.43.30:8080;
    keepalive 32;
}

# ============================================================
# Servidor principal: www.noticias.local
# ============================================================
server {
    listen 80;
    server_name www.noticias.local noticias.local 192.168.43.10;

    access_log /var/log/nginx/noticias_access.log;
    error_log  /var/log/nginx/noticias_error.log;

    # --- Rutas estáticas → VM3 Cache ---
    location ~* \.(css|js|jpg|jpeg|png|gif|ico|html|htm|woff|woff2|ttf|svg)$ {
        proxy_pass         http://cache_backend;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_cache_valid  200 10m;
        add_header         X-Served-By "cache-server";
    }

    location /static/ {
        proxy_pass         http://cache_backend/;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        add_header         X-Served-By "cache-server";
    }

    # --- Rutas dinámicas → VM2 App ---
    location /api/ {
        proxy_pass         http://app_backend;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        add_header         X-Served-By "app-server";
    }

    # --- Raíz: página principal → App ---
    location / {
        proxy_pass         http://app_backend;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # --- Bloquear rutas administrativas (protección extra) ---
    location ~* ^/(admin|wp-admin|phpmyadmin|manager|console) {
        deny all;
        return 403;
    }
}

# ============================================================
# Servidor: api.noticias.local (directo a VM2)
# ============================================================
server {
    listen 80;
    server_name api.noticias.local;

    location / {
        proxy_pass       http://app_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# ============================================================
# Servidor: static.noticias.local (directo a VM3)
# ============================================================
server {
    listen 80;
    server_name static.noticias.local;

    location / {
        proxy_pass       http://cache_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Activar la configuración:

```bash
sudo ln -s /etc/nginx/sites-available/noticias.conf /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default       # Quitar sitio por defecto
sudo nginx -t                                      # Verificar sintaxis
sudo systemctl reload nginx
```

---

### 4. Instalación y Configuración de Fail2ban

```bash
sudo apt install -y fail2ban
sudo systemctl enable fail2ban
```

Crear jail local para NGINX:

```bash
sudo nano /etc/fail2ban/jail.local
```

Contenido:

```ini
[DEFAULT]
bantime  = 600
findtime = 300
maxretry = 5
backend  = auto

# ── Bloquear escaneos de rutas administrativas ──────────────
[nginx-admin-scan]
enabled  = true
port     = http,https
filter   = nginx-admin-scan
logpath  = /var/log/nginx/noticias_access.log
maxretry = 3
bantime  = 900
findtime = 120

# ── Bloquear errores 404 excesivos (escaneo de rutas) ───────
[nginx-404]
enabled  = true
port     = http,https
filter   = nginx-404
logpath  = /var/log/nginx/noticias_access.log
maxretry = 20
bantime  = 600
findtime = 60

# ── SSH básico ───────────────────────────────────────────────
[sshd]
enabled  = true
maxretry = 4
bantime  = 3600
```

Crear filtro para escaneo de rutas admin:

```bash
sudo nano /etc/fail2ban/filter.d/nginx-admin-scan.conf
```

```ini
[Definition]
failregex = ^<HOST> .* "(GET|POST|HEAD) /(admin|wp-admin|phpmyadmin|manager|console|login\.php|config\.php|setup\.php)
ignoreregex =
```

Crear filtro para errores 404:

```bash
sudo nano /etc/fail2ban/filter.d/nginx-404.conf
```

```ini
[Definition]
failregex = ^<HOST> .* "(GET|POST|HEAD) [^"]*" 404
ignoreregex =
```

Reiniciar Fail2ban:

```bash
sudo systemctl restart fail2ban
sudo fail2ban-client status                        # Ver jails activos
sudo fail2ban-client status nginx-admin-scan       # Ver IPs baneadas
```

---

### 5. Pruebas del Proxy

```bash
# Desde otra VM
curl -I http://192.168.43.10/
curl -I http://192.168.43.10/api/articulos
curl -I http://192.168.43.10/static/logo.png

# Ver cabeceras X-Served-By para confirmar enrutamiento
curl -v http://192.168.43.10/logo.jpg 2>&1 | grep "X-Served"
# Debe responder: X-Served-By: cache-server

curl -v http://192.168.43.10/api/noticias 2>&1 | grep "X-Served"
# Debe responder: X-Served-By: app-server
```

Simular escaneo para probar Fail2ban:

```bash
for i in {1..5}; do curl http://192.168.43.10/wp-admin; done
sudo fail2ban-client status nginx-admin-scan   # Verificar baneo
```

---

---

## VM2 — Servidor de Aplicaciones (`192.168.43.20`)

---

### 6. Instalación de Python + Flask (API Dinámica)

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv
mkdir -p /opt/noticias-app
cd /opt/noticias-app
python3 -m venv venv
source venv/bin/activate
pip install flask gunicorn
```

---

### 7. Aplicación Flask — Servidor de Noticias

```bash
nano /opt/noticias-app/app.py
```

```python
from flask import Flask, jsonify
import json, os, datetime

app = Flask(__name__)

# Directorio de artículos (para backup)
ARTICULOS_DIR = "/opt/noticias-app/articulos"
os.makedirs(ARTICULOS_DIR, exist_ok=True)

# Artículos de ejemplo
ARTICULOS = [
    {"id": 1, "titulo": "USFX lanza nueva carrera de Ingeniería", "fecha": "2025-06-01", "contenido": "La universidad amplía su oferta académica..."},
    {"id": 2, "titulo": "Avances en redes de telecomunicaciones", "fecha": "2025-06-02", "contenido": "Expertos debaten el futuro del 6G..."},
    {"id": 3, "titulo": "Bolivia en la era digital", "fecha": "2025-06-03", "contenido": "Inversión en infraestructura tecnológica crece un 40%..."},
]

# Guardar artículos en disco (para backup)
for art in ARTICULOS:
    path = f"{ARTICULOS_DIR}/articulo_{art['id']}.json"
    if not os.path.exists(path):
        with open(path, "w") as f:
            json.dump(art, f, ensure_ascii=False, indent=2)

@app.route("/")
def index():
    return "<h1>Portal de Noticias — Servidor App</h1><p>API activa en /api/</p>"

@app.route("/api/articulos")
def listar_articulos():
    return jsonify({"status": "ok", "total": len(ARTICULOS), "articulos": ARTICULOS})

@app.route("/api/articulos/<int:art_id>")
def obtener_articulo(art_id):
    art = next((a for a in ARTICULOS if a["id"] == art_id), None)
    if art:
        return jsonify(art)
    return jsonify({"error": "Artículo no encontrado"}), 404

@app.route("/api/estado")
def estado():
    return jsonify({
        "servidor": "app.noticias.local",
        "ip": "192.168.43.20",
        "estado": "activo",
        "timestamp": datetime.datetime.now().isoformat()
    })

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

---

### 8. Ejecutar con Gunicorn (producción)

```bash
cd /opt/noticias-app
source venv/bin/activate
gunicorn --workers 2 --bind 0.0.0.0:5000 app:app --daemon \
         --access-logfile /var/log/noticias-app.log \
         --error-logfile  /var/log/noticias-app-error.log
```

Crear servicio systemd para inicio automático:

```bash
sudo nano /etc/systemd/system/noticias-app.service
```

```ini
[Unit]
Description=Noticias Flask App
After=network.target

[Service]
User=www-data
WorkingDirectory=/opt/noticias-app
ExecStart=/opt/noticias-app/venv/bin/gunicorn --workers 2 --bind 0.0.0.0:5000 app:app
Restart=always
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable noticias-app
sudo systemctl start noticias-app
sudo systemctl status noticias-app
```

---

### 9. Verificar Servidor App

```bash
# Desde VM2 misma
curl http://localhost:5000/api/articulos
curl http://localhost:5000/api/estado

# Desde VM1 (proxy)
curl http://192.168.43.20:5000/api/articulos
```

Respuesta esperada:
```json
{
  "status": "ok",
  "total": 3,
  "articulos": [...]
}
```

---

*Proyecto 17 — SIS313 | Universidad San Francisco Xavier de Chuquisaca*
