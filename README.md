# 🍯 Cowrie Honeypot Deployment

> Despliegue de honeypot SSH con **Cowrie** en VPS Hetzner para captura y análisis de vectores de intrusión automatizados.

---

## 📋 Tabla de Contenidos

- [Objetivo](#-objetivo)
- [Stack Tecnológico](#-stack-tecnológico)
- [Especificaciones del VPS](#-especificaciones-del-vps)
- [Hardening del Servidor](#-hardening-del-servidor)
  - [1. Acceso por clave SSH](#1-acceso-por-clave-ssh)
  - [2. Creación de usuario no-root](#2-creación-de-usuario-no-root)
  - [3. Cambio de puerto SSH](#3-cambio-de-puerto-ssh)
  - [4. Firewall de Hetzner Cloud](#4-firewall-de-hetzner-cloud)
  - [5. UFW](#5-ufw)
- [Despliegue del Honeypot](#-despliegue-del-honeypot)
- [Verificación](#-verificación)
- [Logs](#-logs)
- [Actividad Capturada](#-actividad-capturada)
- [Evidencia](#-evidencia)
- [Estructura del Repositorio](#-estructura-del-repositorio)

---

## 🎯 Objetivo

Exponer un servicio SSH falso (honeypot) a internet para estudiar patrones de ataque en entornos reales, capturando intentos de intrusión automatizados para su posterior análisis.

---

## 🛠 Stack Tecnológico

| Componente | Descripción |
|------------|-------------|
| **VPS** | Hetzner Cloud |
| **Plan** | CX21 (2 vCPU, 4 GB RAM, 40 GB SSD) |
| **SO** | Ubuntu 22.04 LTS |
| **Honeypot** | [Cowrie](https://github.com/cowrie/cowrie) (SSH/Telnet honeypot) |
| **Runtime** | Entorno virtual de Python (`venv`) |
| **Firewall** | Hetzner Cloud Firewall (nivel red) + UFW (nivel host) |
| **Redirección** | iptables `nat` + `iptables-persistent` (22 → 2222) |

---

## 🖥 Especificaciones del VPS

```
Proveedor:     Hetzner Cloud
Plan:          CX21
vCPU:          2
RAM:           4 GB
Disco:         40 GB SSD (Local)
Tráfico:       20 TB / mes
Región:        Nuremberg (nbg1)
SO:            Ubuntu 22.04 LTS
Hostname:      ubuntu-ss
IP pública:    91.98.33.155
```

> ⚠️ **Nota de seguridad:** El VPS fue creado sin contraseña de root. El acceso se realiza exclusivamente mediante clave SSH.

---

## 🔒 Hardening del Servidor

### 1. Acceso por clave SSH

Durante la creación de la instancia en Hetzner Console, se seleccionó la opción de **"SSH Key"** en lugar de contraseña. Se generó un par de claves ed25519 localmente:

```bash
# En máquina local
ssh-keygen -t ed25519 -C "honeypot-deploy" -f ~/.ssh/hetzner_honeypot
```

La clave pública fue agregada al proyecto de Hetzner antes del despliegue.

### 2. Creación de usuario no-root

Se creó un usuario dedicado para la administración diaria:

```bash
# Crear usuario
sudo adduser ss

# Agregar al grupo sudo
sudo usermod -aG sudo ss

# Crear directorio .ssh y autorizar clave
sudo mkdir -p /home/ss/.ssh
sudo cp ~/.ssh/authorized_keys /home/ss/.ssh/
sudo chown -R ss:ss /home/ss/.ssh
sudo chmod 700 /home/ss/.ssh
sudo chmod 600 /home/ss/.ssh/authorized_keys
```

Todo el acceso SSH se realiza con el usuario `ss` y escalación a root mediante `sudo`:

![Escalación a root con sudo desde el usuario ss](evidence/admin-root.png)

### 3. Cambio de puerto SSH

Para reducir el ruido de escaneos automatizados y dejar libre el puerto 22 para el honeypot, el SSH **real** opera en el puerto **2200**:

```bash
sudo nano /etc/ssh/sshd_config
```

Cambios aplicados:

```
# Puerto alternativo para SSH real
Port 2200

# Desactivar login de root
PermitRootLogin no

# Solo autenticación por clave
PasswordAuthentication no
PubkeyAuthentication yes

# Solo el usuario administrativo puede acceder
AllowUsers ss
```

```bash
sudo systemctl restart sshd
```

> 🔑 **Acceso administrativo:**
> ```bash
> ssh -p 2200 ss@91.98.33.155
> ```

### 4. Firewall de Hetzner Cloud

Primera capa de filtrado: el **Cloud Firewall de Hetzner**, aplicado directamente al servidor desde el panel de Hetzner. Filtra el tráfico **antes** de que llegue al VPS.

#### Reglas Inbound (entrada)

| # | Protocolo | Puerto | Origen | Propósito |
|---|-----------|--------|--------|-----------|
| 1 | TCP | **22** | Any IPv4 / Any IPv6 | Honeypot Cowrie (expuesto a atacantes) |
| 2 | TCP | **2200** | Any IPv4 / Any IPv6 | SSH administrativo |

Todo el tráfico entrante que no coincide con estas reglas se descarta (política deny implícita).

#### Reglas Outbound (salida)

| # | Protocolo | Puerto | Destino | Propósito |
|---|-----------|--------|---------|-----------|
| 1 | TCP | 80 | Any IPv4 / Any IPv6 | HTTP (actualizaciones, repos) |
| 2 | TCP | 443 | Any IPv4 / Any IPv6 | HTTPS (apt, PyPI, GitHub) |
| 3 | UDP | 53 | Any IPv4 / Any IPv6 | DNS |
| 4 | TCP | 53 | Any IPv4 / Any IPv6 | DNS |
| 5 | UDP | 123 | Any IPv4 / Any IPv6 | NTP (sincronización de reloj) |

> 🛡️ La salida está restringida a lo necesario para operar y actualizar el servidor. Si el honeypot llegara a ser comprometido, el tráfico saliente hacia puertos arbitrarios (C2, spam, escaneo) queda bloqueado a nivel de red.

### 5. UFW

Segunda capa de filtrado, a nivel host:

```bash
sudo apt install -y ufw

sudo ufw allow 2200/tcp   # SSH administrativo
sudo ufw allow 22/tcp     # Entrada pública del honeypot
sudo ufw allow 2222/tcp   # Cowrie (redirección interna)

sudo ufw enable
```

Estado del firewall:

```
$ sudo ufw status numbered
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 2200/tcp                   ALLOW IN    Anywhere
[ 2] 22/tcp                     ALLOW IN    Anywhere
[ 3] 2222/tcp                   ALLOW IN    Anywhere
[ 4] 2200/tcp (v6)              ALLOW IN    Anywhere (v6)
[ 5] 22/tcp (v6)                ALLOW IN    Anywhere (v6)
[ 6] 2222/tcp (v6)              ALLOW IN    Anywhere (v6)
```

![ufw status numbered con las 6 reglas activas](evidence/ufw-status.png)

> 🧅 **Doble capa:** aunque UFW permite el 2222, el Cloud Firewall de Hetzner no lo expone a internet — solo entran 22 y 2200. El 2222 es accesible únicamente de forma local (redirección desde el 22).

---

## 🍯 Despliegue del Honeypot

Cowrie corre en un **entorno virtual de Python** bajo un usuario dedicado sin privilegios.

### Dependencias del sistema

```bash
sudo apt update
sudo apt install -y git python3-venv libssl-dev libffi-dev build-essential python3-dev iptables-persistent
```

> `libssl-dev`, `libffi-dev`, `build-essential` y `python3-dev` son necesarios para compilar dependencias de Cowrie (cryptography, Twisted). `iptables-persistent` mantiene la redirección 22→2222 tras reinicios.

### Usuario dedicado

```bash
sudo adduser --disabled-password --gecos "" cowrie
sudo su - cowrie
```

### Instalación

```bash
# Como usuario cowrie
git clone https://github.com/cowrie/cowrie.git
cd cowrie

python3 -m venv cowrie-env
source cowrie-env/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
```

### Configuración

```bash
nano etc/cowrie.cfg
```

Parámetros clave:

```ini
[honeypot]
hostname = webserver   # hostname falso que verá el atacante

[ssh]
enabled = true
listen_endpoints = tcp:2222:interface=0.0.0.0
```

> 🔌 **Por qué el 2222:** un usuario sin privilegios no puede bindear el puerto 22 (<1024). Cowrie escucha en el **2222** y el tráfico del 22 se redirige a nivel de firewall.

### Arranque

```bash
# Con el venv activado
cowrie start
```

### Redirección del puerto 22 → 2222

```bash
# Como usuario ss (con sudo)
sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222

# Persistencia tras reinicios
sudo netfilter-persistent save
```

El atacante golpea `91.98.33.155:22` y termina hablando con Cowrie, no con el SSH real.

---

## ✅ Verificación

### Puertos en escucha

```bash
$ ss -tlnp | grep -E ':22 |:2200'
LISTEN 0  4096  0.0.0.0:2200  0.0.0.0:*
LISTEN 0  4096     [::]:2200     [::]:*
```

![sshd escuchando únicamente en el puerto 2200](evidence/verificacion-puerto.png)

El `sshd` real escucha únicamente en `:2200` (IPv4 e IPv6). Con Cowrie activo también aparece el `:2222` (`ss -tlnp | grep 2222`).

### Prueba del honeypot

Conectarse al puerto 22 con cualquier usuario: debe responder Cowrie, no el servidor real. Se muestra un banner de Debian GNU/Linux y una shell emulada con el hostname falso (`root@webserver:~#`), filesystem simulado y comandos limitados:

```bash
$ ssh root@91.98.33.155
root@91.98.33.155's password:
...
root@webserver:~# whoami
root
root@webserver:~# pwd
/root
```

![Vista del atacante: shell emulada de Cowrie con el hostname falso webserver](evidence/sesion-atacante-pov.png)

La sesión queda registrada de inmediato en el log de Cowrie — login, cada comando ejecutado y el TTY log de la sesión completa:

```
login attempt [root/1234] succeeded
CMD: whoami
CMD: ls
CMD: pwd
CMD: exit
Closing TTY Log: var/lib/cowrie/tty/40a8c7190e26fbc4ad... after 38399 milliseconds
```

![Sesión de prueba registrada en cowrie.log](evidence/log-sesion-prueba.png)

### Regla de redirección

```bash
$ sudo iptables -t nat -L PREROUTING -n -v
Chain PREROUTING (policy ACCEPT 883 packets, 52692 bytes)
 pkts bytes target   prot opt in out source      destination
 9232  507K REDIRECT tcp  --  *  *   0.0.0.0/0   0.0.0.0/0   tcp dpt:22 redir ports 2222
```

El contador `pkts` acumula el tráfico real redirigido del puerto 22 hacia Cowrie: miles de paquetes de escaneos y ataques desde el despliegue.

---

## 📄 Logs

Cowrie registra toda la actividad capturada en:

```
~/cowrie/var/log/cowrie/cowrie.log    # log de texto plano
~/cowrie/var/log/cowrie/cowrie.json   # eventos estructurados (credenciales, comandos, descargas)
```

Monitoreo en vivo:

```bash
tail -f ~/cowrie/var/log/cowrie/cowrie.log
```

---

## 🎯 Actividad Capturada

Resultados reales registrados por el honeypot desde su despliegue.

### Credenciales más intentadas

Extraídas de `cowrie.json` (eventos `cowrie.login.success` y `cowrie.login.failed`):

| Intentos | usuario:contraseña |
|---------:|--------------------|
| 12 | `345gs5662d34:345gs5662d34` |
| 5 | `ubuntu:ubuntu` |
| 5 | `ubuntu:123456` |
| 5 | `solana:1234` |
| 5 | `root:3245gs5662d34` |
| 4 | `solv:solv123` |
| 4 | `solana:solana` |
| 3 | `root:123456` |
| 2 | `root:r00t` |
| 2 | `root:qwerty` |

![Top de credenciales intentadas por atacantes, extraídas de cowrie.json](evidence/credenciales-capturadas.png)

> 🕵️ Destacan los intentos contra usuarios como `solana` y `solv`: patrones típicos de bots que buscan nodos y validadores de criptomonedas expuestos por SSH, además del clásico diccionario sobre `root` y `ubuntu`.

### Sesiones de atacantes

Ejemplo de sesión capturada en vivo: la IP `92.118.39.50` ingresó como `root` y ejecutó comandos de reconocimiento automatizado (`echo GPU:`, `echo LAST:`, `echo FILTER:`) antes de desconectarse tras ~12.7 segundos. Toda la sesión quedó grabada en un TTY log reproducible con `playlog`.

![Sesión real de un atacante ejecutando reconocimiento, capturada con tail -f](evidence/log-ataque-en-vivo.png)

Otro patrón recurrente: bots escritos en Go (cliente `SSH-2.0-Go`) que, tras un login exitoso (`root/1q2w3e4r`), ejecutan un **script de reconocimiento en una sola línea** que recopila información del sistema —`uname`, arquitectura, uptime, nº de CPUs, modelo de CPU, GPU (`lspci | grep -i vga/nvidia`), últimos logins (`last`)— y prueba el comportamiento de la shell (`bash`, `sh`, `busybox`), devolviendo todo en campos etiquetados (`UNAME:`, `ARCH:`, `CPUS:`, `GPU:`, `LAST:`, `FILTER:`). Típico de botnets que perfilan víctimas para decidir qué payload desplegar:

![Script de reconocimiento automatizado ejecutado por un bot, capturado en cowrie.log](evidence/log-ataque-script.png)

Consulta de las IPs más activas:

```bash
jq -r 'select(.src_ip != null) | .src_ip' ~/cowrie/var/log/cowrie/cowrie.json | sort | uniq -c | sort -rn | head -10
```

---

## 📸 Evidencia

Las capturas están incrustadas en sus secciones correspondientes. Índice de archivos:

| Archivo | Descripción |
|---------|-------------|
| [`credenciales-capturadas.png`](evidence/credenciales-capturadas.png) | Top de credenciales intentadas por atacantes, extraídas de `cowrie.json` |
| [`log-ataque-en-vivo.png`](evidence/log-ataque-en-vivo.png) | Sesión real de un atacante (`92.118.39.50`) ejecutando reconocimiento |
| [`log-ataque-script.png`](evidence/log-ataque-script.png) | Script de reconocimiento automatizado de un bot en Go (`SSH-2.0-Go`) |
| [`sesion-atacante-pov.png`](evidence/sesion-atacante-pov.png) | Vista del atacante: shell emulada de Cowrie (`root@webserver`) |
| [`log-sesion-prueba.png`](evidence/log-sesion-prueba.png) | La misma sesión registrada en `cowrie.log` (login, comandos, TTY log) |
| [`ufw-status.png`](evidence/ufw-status.png) | `ufw status numbered` con las 6 reglas activas (2200/22/2222) |
| [`verificacion-puerto.png`](evidence/verificacion-puerto.png) | `ss -tlnp` mostrando `sshd` en `:2200` e IP pública `91.98.33.155` |
| [`admin-root.png`](evidence/admin-root.png) | Escalación `sudo whoami` → `root` con el usuario `ss` |

---

## 📁 Estructura del Repositorio

```
cowrie-honeypot-deployment/
├── README.md                 # Este archivo
├── LICENSE
├── config/
│   ├── sshd_config.example   # Hardening SSH (puerto 2200)
│   └── cowrie.cfg.example    # Configuración del honeypot
└── evidence/
    ├── credenciales-capturadas.png
    ├── log-ataque-en-vivo.png
    ├── log-ataque-script.png
    ├── sesion-atacante-pov.png
    ├── log-sesion-prueba.png
    ├── ufw-status.png
    ├── verificacion-puerto.png
    └── admin-root.png
```

---

## 📝 Notas

- El SSH **real** opera en el puerto **2200** → `ssh -p 2200 ss@91.98.33.155`.
- El puerto **22** es la cara pública del honeypot; Cowrie escucha en el **2222** y el tráfico se redirige con iptables.
- **Doble capa de firewall:** Cloud Firewall de Hetzner (nivel red) + UFW (nivel host).
- No se utiliza autenticación por contraseña en el acceso administrativo (solo claves ed25519).

---

*Proyecto de portafolio - Infraestructura y Seguridad*
