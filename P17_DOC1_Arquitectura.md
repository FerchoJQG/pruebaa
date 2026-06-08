# Proyecto 17 — Infraestructura de Noticias con CDN Simulado
## Documento 1: Arquitectura General e IPs

---

## 1. Descripción del Proyecto

Simular el backend de un portal de noticias donde:

- Un **proxy inverso NGINX** distribuye solicitudes estáticas (HTML, imágenes) a servidores cache y solicitudes dinámicas a servidores de aplicaciones.
- Un **DNS interno BIND9** resuelve subdominios: `www`, `static`, `api`.
- Se implementa **monitoreo**, **backup de contenido editorial** y **protección con Fail2ban**.

**Red:** Adaptador Puente → Hotspot del teléfono `192.168.43.0/24`

---

## 2. Topología de Red

```
INTERNET / TELÉFONO (192.168.43.1 — Gateway)
        │
        ├─── VM1: Proxy NGINX + Fail2ban     192.168.43.10
        ├─── VM2: Servidor de Aplicaciones   192.168.43.20
        ├─── VM3: Servidor Cache (estático)  192.168.43.30
        └─── VM4: DNS BIND9 + Monitor + BKP  192.168.43.40
```

---

## 3. Tabla de VMs y Roles

| VM  | IP             | Hostname         | Rol Principal                          |
|-----|----------------|------------------|----------------------------------------|
| VM1 | 192.168.43.10  | proxy.noticias.local   | NGINX Proxy Inverso + Fail2ban         |
| VM2 | 192.168.43.20  | app.noticias.local     | Servidor de Aplicaciones (API dinámica)|
| VM3 | 192.168.43.30  | cache.noticias.local   | Servidor Cache (contenido estático)    |
| VM4 | 192.168.43.40  | dns.noticias.local     | DNS BIND9 + Monitoreo + Backup         |

---

## 4. Subdominios DNS Requeridos

| Subdominio                  | Apunta a       | Propósito                             |
|-----------------------------|----------------|---------------------------------------|
| `www.noticias.local`        | 192.168.43.10  | Portal principal (vía proxy)          |
| `static.noticias.local`     | 192.168.43.30  | Contenido estático (imágenes, HTML)   |
| `api.noticias.local`        | 192.168.43.20  | API dinámica (artículos, datos)       |
| `dns.noticias.local`        | 192.168.43.40  | Servidor DNS interno                  |
| `monitor.noticias.local`    | 192.168.43.40  | Panel de monitoreo                    |

---

## 5. Flujo de Solicitudes

```
Cliente (192.168.43.x)
        │
        ▼
[VM1 - NGINX Proxy :80]
        │
        ├── /static/* o archivos .css/.js/.jpg/.png
        │       └──▶ [VM3 - Servidor Cache :8080]
        │
        └── /api/* o rutas dinámicas
                └──▶ [VM2 - Servidor App :5000]

[VM4 - BIND9 :53] ◀── Resolución de nombres para todas las VMs
[VM4 - Monitor]   ◀── Revisa estado de VM3 (cache)
[VM4 - Backup]    ──▶ Copia artículos desde VM2
```

---

## 6. Configuración de Red (Adaptador Puente)

En cada VM, configurar IP estática. Ejemplo con **Netplan** (Ubuntu 22.04):

```yaml
# /etc/netplan/00-installer-config.yaml
network:
  version: 2
  ethernets:
    enp0s3:                        # Ajustar al nombre de interfaz real
      dhcp4: false
      addresses:
        - 192.168.43.10/24         # Cambiar según la VM
      routes:
        - to: default
          via: 192.168.43.1
      nameservers:
        addresses:
          - 192.168.43.40          # DNS interno (VM4)
          - 8.8.8.8                # Fallback externo
```

Aplicar con:
```bash
sudo netplan apply
```

> **Repetir para cada VM cambiando solo la dirección IP.**

---

## 7. Requisitos Previos en Todas las VMs

```bash
# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar herramientas básicas
sudo apt install -y curl wget net-tools iputils-ping dnsutils

# Verificar conectividad desde cada VM
ping -c 3 192.168.43.1        # Gateway (teléfono)
ping -c 3 192.168.43.10       # Proxy
ping -c 3 192.168.43.40       # DNS
```

---

## 8. División de Trabajo (4 Personas)

| Integrante | VM  | Responsabilidad                                             | Documentos  |
|------------|-----|-------------------------------------------------------------|-------------|
| Persona 1  | VM1 | NGINX Proxy Inverso + Fail2ban                             | DOC2        |
| Persona 2  | VM2 | Servidor de Aplicaciones + contenido dinámico              | DOC2        |
| Persona 3  | VM3 | Servidor Cache + contenido estático                        | DOC3        |
| Persona 4  | VM4 | DNS BIND9 + Monitoreo + Backup editorial                   | DOC3 + DOC4 |

---

## 9. Verificación Final de Arquitectura

```bash
# Desde cualquier VM (con DNS apuntando a 192.168.43.40):
nslookup www.noticias.local
nslookup static.noticias.local
nslookup api.noticias.local

# Probar proxy
curl http://www.noticias.local/
curl http://www.noticias.local/api/articulos
curl http://www.noticias.local/static/logo.png
```

---

*Proyecto 17 — SIS313 | Universidad San Francisco Xavier de Chuquisaca*
