# Proyecto 17 — Infraestructura de Noticias con CDN Simulado
## Documento 3: Servidor Cache (VM3) + DNS BIND9 (VM4) + Monitoreo

---

## VM3 — Servidor Cache / Estático (`192.168.43.30`)

---

### 1. Instalación de NGINX como Servidor de Archivos Estáticos

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable nginx
```

---

### 2. Preparar Directorio de Contenido Estático

```bash
sudo mkdir -p /var/www/static/images
sudo mkdir -p /var/www/static/css
sudo mkdir -p /var/www/static/js

# Crear archivos de ejemplo
sudo tee /var/www/static/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html lang="es">
<head><meta charset="UTF-8"><title>Portal Noticias — Estático</title></head>
<body>
  <h1>Servidor de Contenido Estático</h1>
  <img src="/images/logo.png" alt="Logo" onerror="this.alt='[logo.png]'">
  <p>Servido desde <strong>cache.noticias.local (192.168.43.30)</strong></p>
</body>
</html>
EOF

# Crear imagen placeholder
sudo apt install -y imagemagick
sudo convert -size 200x80 xc:steelblue -fill white \
    -gravity Center -pointsize 18 -annotate 0 "NOTICIAS.LOCAL" \
    /var/www/static/images/logo.png

# CSS de ejemplo
sudo tee /var/www/static/css/styles.css > /dev/null <<'EOF'
body { font-family: Arial, sans-serif; background: #f5f5f5; margin: 2rem; }
h1   { color: #2c3e50; }
EOF

sudo chown -R www-data:www-data /var/www/static
```

---

### 3. Configuración NGINX — Servidor Caché

```bash
sudo nano /etc/nginx/sites-available/cache.conf
```

```nginx
server {
    listen 8080;
    server_name cache.noticias.local static.noticias.local 192.168.43.30;

    root /var/www/static;

    access_log /var/log/nginx/cache_access.log;
    error_log  /var/log/nginx/cache_error.log;

    # Cabeceras de caché para el cliente
    location ~* \.(jpg|jpeg|png|gif|ico|svg|webp)$ {
        expires 7d;
        add_header Cache-Control "public, immutable";
        add_header X-Cache-Server "static-vm3";
        try_files $uri $uri/ =404;
    }

    location ~* \.(css|js|woff|woff2|ttf)$ {
        expires 1d;
        add_header Cache-Control "public";
        add_header X-Cache-Server "static-vm3";
        try_files $uri $uri/ =404;
    }

    location ~* \.(html|htm)$ {
        expires 10m;
        add_header X-Cache-Server "static-vm3";
        try_files $uri $uri/ =404;
    }

    # Ruta de estado para monitoreo
    location /health {
        add_header Content-Type text/plain;
        return 200 "cache-server OK\n";
    }

    location / {
        try_files $uri $uri/ =404;
        add_header X-Cache-Server "static-vm3";
    }
}
```

Activar:

```bash
sudo ln -s /etc/nginx/sites-available/cache.conf /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

---

### 4. Verificar Servidor Cache

```bash
# Desde VM3 misma
curl http://localhost:8080/health
curl -I http://localhost:8080/images/logo.png
curl -I http://localhost:8080/css/styles.css

# Desde VM1 (proxy)
curl -I http://192.168.43.30:8080/health
curl -I http://192.168.43.30:8080/images/logo.png
```

Respuesta esperada en cabeceras:
```
X-Cache-Server: static-vm3
Cache-Control: public, immutable
```

---

---

## VM4 — DNS BIND9 (`192.168.43.40`)

---

### 5. Instalación de BIND9

```bash
sudo apt update
sudo apt install -y bind9 bind9utils bind9-doc
sudo systemctl enable named
```

---

### 6. Configuración de Opciones BIND9

```bash
sudo nano /etc/bind/named.conf.options
```

```
options {
    directory "/var/cache/bind";

    // Reenviar consultas externas a DNS de Google
    forwarders {
        8.8.8.8;
        8.8.4.4;
    };
    forward only;

    // Permitir consultas desde la red interna
    allow-query { 192.168.43.0/24; localhost; };

    // Recursividad solo para la red interna
    allow-recursion { 192.168.43.0/24; localhost; };

    dnssec-validation no;
    listen-on { any; };
};
```

---

### 7. Declarar Zonas en named.conf.local

```bash
sudo nano /etc/bind/named.conf.local
```

```
// Zona directa: noticias.local
zone "noticias.local" {
    type master;
    file "/etc/bind/zones/db.noticias.local";
};

// Zona inversa: 192.168.43.x
zone "43.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.43";
};
```

---

### 8. Crear Archivos de Zona

```bash
sudo mkdir -p /etc/bind/zones
```

**Zona Directa:**

```bash
sudo nano /etc/bind/zones/db.noticias.local
```

```dns
$TTL    604800
@   IN  SOA dns.noticias.local. admin.noticias.local. (
                  2025060101  ; Serial (AÑO+MES+DIA+NN)
                  604800      ; Refresh (7 días)
                   86400      ; Retry   (1 día)
                 2419200      ; Expire  (28 días)
                  604800 )    ; Negative Cache TTL

; Servidores de nombres
@           IN  NS  dns.noticias.local.

; Registros A — Infraestructura
dns         IN  A   192.168.43.40
proxy       IN  A   192.168.43.10
app         IN  A   192.168.43.20
cache       IN  A   192.168.43.30

; Subdominios del portal
www         IN  A   192.168.43.10
static      IN  A   192.168.43.30
api         IN  A   192.168.43.20
monitor     IN  A   192.168.43.40

; Alias (CNAME)
noticias    IN  CNAME   www.noticias.local.
```

**Zona Inversa:**

```bash
sudo nano /etc/bind/zones/db.192.168.43
```

```dns
$TTL    604800
@   IN  SOA dns.noticias.local. admin.noticias.local. (
                  2025060101
                  604800
                   86400
                 2419200
                  604800 )

@       IN  NS  dns.noticias.local.

; PTR Records: último octeto → hostname
10      IN  PTR proxy.noticias.local.
20      IN  PTR app.noticias.local.
30      IN  PTR cache.noticias.local.
40      IN  PTR dns.noticias.local.
```

---

### 9. Validar y Arrancar BIND9

```bash
# Verificar sintaxis de zonas
sudo named-checkconf
sudo named-checkzone noticias.local /etc/bind/zones/db.noticias.local
sudo named-checkzone 43.168.192.in-addr.arpa /etc/bind/zones/db.192.168.43

# Reiniciar servicio
sudo systemctl restart named
sudo systemctl status named
```

---

### 10. Configurar DNS en Todas las VMs

En cada VM editar `/etc/netplan/00-installer-config.yaml` y agregar:

```yaml
nameservers:
  addresses:
    - 192.168.43.40
    - 8.8.8.8
```

Luego:

```bash
sudo netplan apply
```

---

### 11. Pruebas DNS

```bash
# Desde cualquier VM (con DNS configurado a 192.168.43.40)
nslookup www.noticias.local        192.168.43.40
nslookup static.noticias.local     192.168.43.40
nslookup api.noticias.local        192.168.43.40

dig www.noticias.local @192.168.43.40
dig -x 192.168.43.10  @192.168.43.40   # Zona inversa

# Resultado esperado para www:
# www.noticias.local → 192.168.43.10
```

---

## VM4 — Monitoreo de Servidores Cache

---

### 12. Script de Monitoreo (chequeo del servidor cache VM3)

```bash
sudo mkdir -p /opt/monitor
sudo nano /opt/monitor/check_cache.sh
```

```bash
#!/bin/bash
# ============================================================
# Monitor: verifica disponibilidad del servidor cache (VM3)
# ============================================================
LOG="/var/log/monitor_cache.log"
CACHE_URL="http://192.168.43.30:8080/health"
FECHA=$(date '+%Y-%m-%d %H:%M:%S')

HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" --max-time 5 "$CACHE_URL")

if [ "$HTTP_STATUS" -eq 200 ]; then
    echo "[$FECHA] ✅ CACHE OK — HTTP $HTTP_STATUS" >> "$LOG"
else
    echo "[$FECHA] ❌ CACHE DOWN — HTTP $HTTP_STATUS" >> "$LOG"
    # Alerta simple (puede ampliarse con mail o webhook)
    wall "⚠️  ALERTA: Servidor Cache (VM3) no responde! Código: $HTTP_STATUS"
fi
```

```bash
sudo chmod +x /opt/monitor/check_cache.sh
```

Programar ejecución cada 2 minutos con cron:

```bash
sudo crontab -e
```

Agregar línea:

```
*/2 * * * * /opt/monitor/check_cache.sh
```

Ver log en tiempo real:

```bash
tail -f /var/log/monitor_cache.log
```

---

### 13. Script de Estado General (todas las VMs)

```bash
sudo nano /opt/monitor/check_all.sh
```

```bash
#!/bin/bash
echo "========================================"
echo " ESTADO DE INFRAESTRUCTURA — $(date '+%H:%M:%S')"
echo "========================================"

check_host() {
    local nombre="$1"
    local ip="$2"
    local puerto="$3"
    local ruta="${4:-/}"

    if curl -s -o /dev/null -w "%{http_code}" --max-time 3 \
            "http://${ip}:${puerto}${ruta}" | grep -qE "^[23]"; then
        echo " ✅  $nombre ($ip:$puerto) — ACTIVO"
    else
        echo " ❌  $nombre ($ip:$puerto) — SIN RESPUESTA"
    fi
}

check_host "Proxy NGINX   (VM1)" "192.168.43.10" "80"    "/"
check_host "App Server    (VM2)" "192.168.43.20" "5000"  "/api/estado"
check_host "Cache Server  (VM3)" "192.168.43.30" "8080"  "/health"

echo "----------------------------------------"
echo " DNS:"
if dig +short www.noticias.local @192.168.43.40 | grep -q "192.168.43"; then
    echo " ✅  BIND9 (VM4) — Resolviendo correctamente"
else
    echo " ❌  BIND9 (VM4) — Error de resolución"
fi
echo "========================================"
```

```bash
sudo chmod +x /opt/monitor/check_all.sh
/opt/monitor/check_all.sh    # Ejecutar manualmente
```

---

*Proyecto 17 — SIS313 | Universidad San Francisco Xavier de Chuquisaca*
