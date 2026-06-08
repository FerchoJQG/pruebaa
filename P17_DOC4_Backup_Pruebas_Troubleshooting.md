# Proyecto 17 — Infraestructura de Noticias con CDN Simulado
## Documento 4: Backup de Contenido Editorial + Pruebas Finales + Troubleshooting

---

## VM4 — Backup de Contenido Editorial

---

### 1. Descripción del Sistema de Backup

El **contenido editorial** (artículos del portal) reside en VM2 (`/opt/noticias-app/articulos/`).  
VM4 actúa como servidor de respaldo: descarga y almacena copias de los artículos usando `rsync` sobre SSH.

```
VM2 (192.168.43.20) /opt/noticias-app/articulos/
        │
        │  rsync vía SSH
        ▼
VM4 (192.168.43.40) /opt/backup/noticias/
```

---

### 2. Configurar SSH sin Contraseña (VM4 → VM2)

En **VM4** generar par de claves:

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_backup -N ""
```

Copiar clave pública a **VM2**:

```bash
ssh-copy-id -i ~/.ssh/id_backup.pub usuario@192.168.43.20
# Reemplazar "usuario" por el usuario real de VM2 (ej: ubuntu, vagrant, alumno)
```

Verificar acceso sin contraseña:

```bash
ssh -i ~/.ssh/id_backup usuario@192.168.43.20 "echo Conexion OK"
```

---

### 3. Script de Backup

```bash
sudo mkdir -p /opt/backup/noticias
sudo nano /opt/backup/backup_editorial.sh
```

```bash
#!/bin/bash
# ============================================================
# Backup de artículos editoriales desde VM2 hacia VM4
# ============================================================

# Configuración
ORIGEN_HOST="192.168.43.20"
ORIGEN_USER="ubuntu"                          # Cambiar al usuario real de VM2
ORIGEN_DIR="/opt/noticias-app/articulos/"
DESTINO_BASE="/opt/backup/noticias"
CLAVE_SSH="/root/.ssh/id_backup"
LOG="/var/log/backup_editorial.log"
MAX_VERSIONES=7                               # Días de historial a conservar

FECHA=$(date '+%Y-%m-%d_%H-%M-%S')
DESTINO_HOY="${DESTINO_BASE}/${FECHA}"

echo "============================================" >> "$LOG"
echo "[$(date '+%Y-%m-%d %H:%M:%S')] Iniciando backup..." >> "$LOG"

# Crear directorio destino de esta ejecución
mkdir -p "$DESTINO_HOY"

# Ejecutar rsync
rsync -avz --delete \
    -e "ssh -i $CLAVE_SSH -o StrictHostKeyChecking=no" \
    "${ORIGEN_USER}@${ORIGEN_HOST}:${ORIGEN_DIR}" \
    "${DESTINO_HOY}/" >> "$LOG" 2>&1

RESULTADO=$?

if [ $RESULTADO -eq 0 ]; then
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] ✅ Backup completado en: $DESTINO_HOY" >> "$LOG"
    ARCHIVOS=$(ls "$DESTINO_HOY" | wc -l)
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] Archivos respaldados: $ARCHIVOS" >> "$LOG"
else
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] ❌ ERROR en backup (código: $RESULTADO)" >> "$LOG"
fi

# Limpiar versiones antiguas (conservar solo las últimas MAX_VERSIONES)
VERSIONES_TOTAL=$(ls -d ${DESTINO_BASE}/2*/ 2>/dev/null | wc -l)
if [ "$VERSIONES_TOTAL" -gt "$MAX_VERSIONES" ]; then
    ELIMINAR=$(( VERSIONES_TOTAL - MAX_VERSIONES ))
    ls -d ${DESTINO_BASE}/2*/ | head -n "$ELIMINAR" | while read dir; do
        rm -rf "$dir"
        echo "[$(date '+%Y-%m-%d %H:%M:%S')] 🗑  Versión antigua eliminada: $dir" >> "$LOG"
    done
fi

echo "============================================" >> "$LOG"
```

```bash
sudo chmod +x /opt/backup/backup_editorial.sh
```

---

### 4. Programar Backup Automático (cada 6 horas)

```bash
sudo crontab -e
```

Agregar:

```
# Backup editorial cada 6 horas
0 */6 * * * /opt/backup/backup_editorial.sh

# Backup diario a las 02:00 AM
0 2 * * * /opt/backup/backup_editorial.sh
```

Ver logs:

```bash
tail -f /var/log/backup_editorial.log
ls -lh /opt/backup/noticias/
```

---

### 5. Script de Restauración

```bash
sudo nano /opt/backup/restaurar_editorial.sh
```

```bash
#!/bin/bash
# ============================================================
# Restaurar artículos editoriales desde backup hacia VM2
# ============================================================

DESTINO_HOST="192.168.43.20"
DESTINO_USER="ubuntu"                         # Cambiar al usuario real de VM2
DESTINO_DIR="/opt/noticias-app/articulos/"
BACKUP_BASE="/opt/backup/noticias"
CLAVE_SSH="/root/.ssh/id_backup"

echo ""
echo "====== RESTAURACIÓN DE ARTÍCULOS EDITORIALES ======"
echo ""

# Listar versiones disponibles
echo "Versiones de backup disponibles:"
ls -1d ${BACKUP_BASE}/2*/ 2>/dev/null | nl -v 1
echo ""

read -p "Número de versión a restaurar (o 'ultima' para la más reciente): " SELECCION

if [ "$SELECCION" = "ultima" ]; then
    VERSION=$(ls -1d ${BACKUP_BASE}/2*/ 2>/dev/null | tail -1)
else
    VERSION=$(ls -1d ${BACKUP_BASE}/2*/ 2>/dev/null | sed -n "${SELECCION}p")
fi

if [ -z "$VERSION" ]; then
    echo "❌ Versión no encontrada."
    exit 1
fi

echo ""
echo "Restaurando desde: $VERSION"
read -p "¿Confirmar restauración? (s/n): " CONF

if [ "$CONF" != "s" ]; then
    echo "Operación cancelada."
    exit 0
fi

rsync -avz \
    -e "ssh -i $CLAVE_SSH -o StrictHostKeyChecking=no" \
    "${VERSION}" \
    "${DESTINO_USER}@${DESTINO_HOST}:${DESTINO_DIR}" 

if [ $? -eq 0 ]; then
    echo "✅ Restauración completada exitosamente."
    # Reiniciar app en VM2
    ssh -i $CLAVE_SSH "${DESTINO_USER}@${DESTINO_HOST}" \
        "sudo systemctl restart noticias-app"
    echo "✅ Servicio reiniciado en VM2."
else
    echo "❌ Error durante la restauración."
fi
```

```bash
sudo chmod +x /opt/backup/restaurar_editorial.sh
```

---

### 6. Ejecutar Backup Manual y Verificar

```bash
# Ejecutar backup ahora
sudo /opt/backup/backup_editorial.sh

# Ver resultado
ls -lh /opt/backup/noticias/
cat /var/log/backup_editorial.log

# Restaurar (interactivo)
sudo /opt/backup/restaurar_editorial.sh
```

---

---

## Pruebas de Integración Final

---

### 7. Checklist de Verificación del Proyecto

#### DNS (VM4)
```bash
# Desde cualquier VM con DNS=192.168.43.40
nslookup www.noticias.local
# → 192.168.43.10  ✅

nslookup static.noticias.local
# → 192.168.43.30  ✅

nslookup api.noticias.local
# → 192.168.43.20  ✅

dig -x 192.168.43.10 @192.168.43.40
# → proxy.noticias.local  ✅
```

#### Proxy NGINX (VM1)
```bash
# Página principal → debe servir desde VM2
curl -I http://www.noticias.local/
# Header: X-Served-By: app-server  ✅

# Contenido estático → debe servir desde VM3
curl -I http://www.noticias.local/images/logo.png
# Header: X-Served-By: cache-server  ✅

# API dinámica → debe responder con JSON
curl http://www.noticias.local/api/articulos
# {"status":"ok","total":3,"articulos":[...]}  ✅

# Ruta admin → debe bloquearse
curl -I http://www.noticias.local/wp-admin
# HTTP 403  ✅
```

#### Servidor Cache (VM3)
```bash
curl http://192.168.43.30:8080/health
# cache-server OK  ✅

curl -I http://192.168.43.30:8080/images/logo.png
# X-Cache-Server: static-vm3  ✅
```

#### Servidor App (VM2)
```bash
curl http://192.168.43.20:5000/api/articulos
# JSON con artículos  ✅

curl http://192.168.43.20:5000/api/estado
# {"servidor":"app.noticias.local","estado":"activo",...}  ✅
```

#### Fail2ban (VM1)
```bash
# Simular escaneo desde VM2 o VM3
for i in {1..5}; do
    curl -s http://192.168.43.10/wp-admin > /dev/null
done

# En VM1: verificar baneo
sudo fail2ban-client status nginx-admin-scan
# IPs baneadas deben aparecer  ✅

# Ver log de accesos
sudo tail -20 /var/log/nginx/noticias_access.log
```

#### Backup (VM4)
```bash
sudo /opt/backup/backup_editorial.sh
ls /opt/backup/noticias/
# Directorio con fecha creado  ✅

cat /var/log/backup_editorial.log
# "Backup completado"  ✅
```

#### Monitoreo (VM4)
```bash
sudo /opt/monitor/check_all.sh
# Todos los servicios en ACTIVO  ✅

tail -10 /var/log/monitor_cache.log
# "CACHE OK"  ✅
```

---

### 8. Prueba de Flujo Completo (Demo)

Ejecutar desde **cualquier PC conectada al hotspot** o desde las propias VMs:

```bash
# 1. Verificar DNS
nslookup www.noticias.local 192.168.43.40

# 2. Acceder al portal principal
curl http://www.noticias.local/

# 3. Obtener artículos via API
curl http://www.noticias.local/api/articulos | python3 -m json.tool

# 4. Obtener imagen estática (debe venir del cache)
curl -I http://www.noticias.local/images/logo.png

# 5. Intentar acceso admin (debe bloquear)
curl -I http://www.noticias.local/admin

# 6. Ver estado del monitoreo
ssh vm4 /opt/monitor/check_all.sh
```

---

## Troubleshooting

---

### 9. Problemas Comunes y Soluciones

#### NGINX no enruta al upstream correcto
```bash
# Verificar que los upstreams estén respondiendo
curl http://192.168.43.20:5000/api/estado
curl http://192.168.43.30:8080/health

# Ver logs de error del proxy
sudo tail -50 /var/log/nginx/noticias_error.log
```

#### DNS no resuelve
```bash
# En VM4: verificar que BIND9 esté activo
sudo systemctl status named
sudo journalctl -u named --no-pager -n 30

# Verificar sintaxis de zonas
sudo named-checkzone noticias.local /etc/bind/zones/db.noticias.local

# En clientes: verificar que /etc/resolv.conf tenga la IP correcta
cat /etc/resolv.conf
# nameserver 192.168.43.40
```

#### Fail2ban no bloquea
```bash
# Verificar estado del jail
sudo fail2ban-client status
sudo fail2ban-client status nginx-admin-scan

# Ver log de fail2ban
sudo tail -30 /var/log/fail2ban.log

# Reiniciar si hay problemas
sudo systemctl restart fail2ban
```

#### Backup falla por SSH
```bash
# Verificar conectividad SSH desde VM4 a VM2
ssh -i /root/.ssh/id_backup ubuntu@192.168.43.20 "echo OK"

# Si falla, regenerar claves
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_backup -N "" -y
ssh-copy-id -i ~/.ssh/id_backup.pub ubuntu@192.168.43.20
```

#### VM2 App no inicia
```bash
sudo systemctl status noticias-app
sudo journalctl -u noticias-app -n 30

# Reiniciar manualmente
cd /opt/noticias-app && source venv/bin/activate
python3 app.py   # Para ver errores directamente
```

#### IP del teléfono cambia
Si el hotspot asigna una nueva dirección `192.168.43.x` al gateway:
```bash
# Verificar gateway actual
ip route show default
# Actualizar netplan en todas las VMs si es necesario
```

---

### 10. Comandos de Referencia Rápida

| Acción                         | Comando                                          |
|--------------------------------|--------------------------------------------------|
| Recargar NGINX                 | `sudo systemctl reload nginx`                   |
| Ver logs NGINX                 | `sudo tail -f /var/log/nginx/noticias_access.log` |
| Ver IPs baneadas Fail2ban       | `sudo fail2ban-client status nginx-admin-scan`  |
| Reiniciar BIND9                | `sudo systemctl restart named`                  |
| Probar resolución DNS          | `nslookup www.noticias.local 192.168.43.40`     |
| Ejecutar backup manual         | `sudo /opt/backup/backup_editorial.sh`          |
| Estado de todos los servicios  | `sudo /opt/monitor/check_all.sh`                |
| Ver log de monitoreo           | `tail -f /var/log/monitor_cache.log`            |

---

*Proyecto 17 — SIS313 | Universidad San Francisco Xavier de Chuquisaca*
