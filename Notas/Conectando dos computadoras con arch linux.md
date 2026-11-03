# Conexión SSH entre dos equipos Arch Linux por cable Ethernet directo

Guía paso a paso para conectar **dos computadoras con Arch Linux unidas
directamente por un cable Ethernet**, sin router ni switch, usando SSH con
autenticación por clave.

> **¿Es posible con un solo cable, sin router ni switch?**
> **Sí.** Dos tarjetas Ethernet modernas negocian el enlace por sí solas
> (Auto-MDIX), así que un **cable de parcheo normal** (Cat5e o Cat6) conectado de
> PC a PC funciona. No necesitas router, switch, DHCP ni Internet.
>
> Lo que **sí** necesitas es asignar una **IP estática en cada extremo** dentro
> de la misma subred: al no haber router, **nadie reparte direcciones DHCP**.
>
> **Única excepción de hardware**: si alguna de las dos tarjetas es 10/100 muy
> antigua y no implementa Auto-MDIX, el enlace no levantará con un cable normal y
> necesitarás un **cable cruzado (crossover)**. En equipos con Gigabit (lo normal
> desde hace años) el cable normal es suficiente.

> **Convenciones de esta guía**
> - **Servidor**: equipo al que te conectas → IP `10.10.10.1/24`, usuario `ana`.
> - **Cliente**: equipo desde el que te conectas → IP `10.10.10.2/24`, usuario `bruno`.
> - Interfaz Ethernet de ejemplo: `enp3s0` (cámbiala por la tuya en cada equipo).
> - **Sin puerta de enlace y sin DNS** en el enlace directo: no hacen falta para SSH.
>
> Se usa `10.10.10.0/24` porque no suele chocar con las redes domésticas
> habituales (`192.168.1.0/24`, `192.168.0.0/24`). Si tu Wi-Fi ya usa
> `10.10.10.x`, elige otra, por ejemplo `10.20.30.0/24`.

---

## Índice

1. [Requisitos y alcance](#1-requisitos-y-alcance)
2. [Comprobar el estado inicial esperado](#2-comprobar-el-estado-inicial-esperado)
3. [Configurar el enlace directo con IP estática](#3-configurar-el-enlace-directo-con-ip-estática)
4. [Verificar la conectividad del enlace](#4-verificar-la-conectividad-del-enlace)
5. [Instalar OpenSSH en ambos equipos](#5-instalar-openssh-en-ambos-equipos)
6. [Configurar el servidor](#6-configurar-el-servidor)
7. [Abrir el firewall](#7-abrir-el-firewall)
8. [Primera conexión (usuario y contraseña)](#8-primera-conexión-usuario-y-contraseña)
9. [Autenticación por clave SSH](#9-autenticación-por-clave-ssh)
10. [Archivo de configuración del cliente](#10-archivo-de-configuración-del-cliente)
11. [Endurecer el servidor](#11-endurecer-el-servidor)
12. [Opcional: nombre de host sin DNS](#12-opcional-nombre-de-host-sin-dns)
13. [Solución de problemas](#13-solución-de-problemas)
14. [Puntos clave para que todo salga bien](#14-puntos-clave-para-que-todo-salga-bien)
15. [Checklist final](#15-checklist-final)

---

## 1. Requisitos y alcance

### 1.1 Lo que necesitas

- **Un cable Ethernet** Cat5e o Cat6 (para 1 Gbps). Un Cat5 antiguo también
  sirve, pero puede negociar a 100 Mbps.
- **Un puerto Ethernet libre en cada equipo**. Si un portátil no tiene, vale un
  adaptador **USB‑Ethernet** (aparece como otra interfaz, por ejemplo `enp0s20u1`).
- **Arch Linux** en ambos equipos, actualizado:

  ```bash
  sudo pacman -Syu
  ```

- **Acceso físico o por consola** a ambos equipos (por si una configuración de
  red corta el acceso remoto).
- **Un plan de direcciones**, por ejemplo:

| Equipo   | IP           | Máscara                 | Puerta de enlace | DNS         |
| -------- | ------------ | ----------------------- | ---------------- | ----------- |
| Servidor | `10.10.10.1` | `/24` (`255.255.255.0`) | *(ninguna)*      | *(ninguno)* |
| Cliente  | `10.10.10.2` | `/24`                   | *(ninguna)*      | *(ninguno)* |

### 1.2 Lo que **no** necesitas

- Router, switch, access point ni módem.
- Servidor DHCP: **no hay**, por eso las IPs son manuales.
- Conexión a Internet en ese cable.
- DNS: SSH funciona perfectamente por IP.
- Cable cruzado, salvo hardware 10/100 antiguo sin Auto-MDIX.

### 1.3 Limitaciones del enlace directo

- **Sin Internet ni DNS** en esa interfaz. Si el equipo tiene Wi‑Fi, este sigue
  funcionando por su cuenta; simplemente no debe usarse como ruta hacia
  `10.10.10.0/24`.
- **No pongas puerta de enlace** en la interfaz del cable directo. Si lo haces,
  puedes romper la salida a Internet del equipo. La ruta a `10.10.10.0/24` se
  crea sola al asignar la IP.
- Ambos equipos deben estar **encendidos y con el cable puesto**; no hay nada
  más en la red.
- Si quieres que el cliente también tenga Internet a través del servidor, eso es
  otro tema (NAT/compartir conexión); se menciona como opción en 3.5, pero **no
  es necesario para SSH**.

---

## 2. Comprobar el estado inicial esperado

Antes de configurar nada, verifica que **cada equipo parte de un estado
conocido**. Ejecuta las comprobaciones en ambos y anota los resultados. Si algo
no coincide con lo esperado, corrígelo antes de continuar: así no confundes un
problema de cable, IP o firewall con un fallo de SSH.

### 2.1 Sistema operativo y actualización

```bash
cat /etc/os-release
uname -r
```

Esperado: `ID=arch`, `NAME="Arch Linux"` y un kernel reciente.

```bash
sudo pacman -Syu
```

Esperado: actualización sin errores. Si `pacman` se queja de la base de datos o
de un `db.lck`, resuélvelo **antes** de seguir.

### 2.2 Identificar la interfaz Ethernet y comprobar el enlace físico

```bash
ip -brief link
```

Esperado: una interfaz cableada (`enp3s0`, `eno1`, `eth0`, `enp0s20u1`…) en
estado `UP`. La interfaz Wi‑Fi (`wlan0`, `wlp2s0`…) es otra distinta.

Con el cable ya conectado en ambos extremos:

```bash
ip -brief link show enp3s0
cat /sys/class/net/enp3s0/carrier     # 1 = hay enlace físico, 0 = no
sudo ethtool enp3s0 | grep -E 'Speed|Duplex|Link detected'
```

Esperado:

- La salida de `ip` incluye `LOWER_UP` (señal de que hay portadora).
- `carrier` devuelve `1`.
- `Link detected: yes` y, si es Gigabit, `Speed: 1000Mb/s` y `Duplex: Full`.

Si `ethtool` no está instalado: `sudo pacman -S ethtool`.

> **Si `carrier` es `0`**: el enlace físico no existe. Revisa que el cable esté
> bien insertado en ambos extremos, prueba otro cable/puerto y, en hardware muy
> antiguo, considera un cable cruzado. No sigas hasta ver `carrier=1`.

### 2.3 Direcciones IP actuales

```bash
ip -4 -brief address
ip route
```

Esperado antes de configurar:

- La interfaz del cable **no tiene IPv4** (o tiene una `169.254.x.x` autogenerada).
- No existe una ruta `default` por la interfaz del cable. Si hay Wi‑Fi, su ruta
  `default` debe seguir intacta.

### 2.4 Usuario, home y shell

En el servidor:

```bash
id ana
getent passwd ana
ls -ld /home/ana
```

Esperado:

- El usuario existe y tiene home (`/home/ana`).
- Su shell **no** es `/usr/sbin/nologin` ni `/bin/false`.
- El home no es escribible por grupo/otros (`drwx------` o `drwxr-xr-x`).

Confirma que puedes iniciar sesión con esa cuenta (consola local o `su - ana`).

### 2.5 Estado de SSH: punto de partida limpio

```bash
pacman -Q openssh
systemctl status sshd.service
ss -tlnp | grep ':22'
```

Esperado en un equipo **sin configurar**:

- `openssh` no instalado → `error: package 'openssh' was not found`.
- `sshd.service` inactivo o inexistente.
- Nada escuchando en el puerto 22.

Si ya está instalado o activo **no es un error**: hay una configuración previa.
Anótalo y revisa `/etc/ssh/sshd_config` antes de sobrescribir nada.

```bash
sudo ss -tlnp | grep ':22'
sudo lsof -iTCP:22 -sTCP:LISTEN 2>/dev/null
```

Esperado: sin resultados, o solo `sshd` si ya lo tenías configurado.

### 2.6 Firewall

```bash
systemctl is-active ufw firewalld nftables iptables 2>/dev/null
sudo ufw status verbose 2>/dev/null
sudo firewall-cmd --state 2>/dev/null
sudo nft list ruleset 2>/dev/null | head -n 20
```

Esperado: saber **si hay firewall activo** y su política de entrada. Si hay uno,
deberás permitir el puerto SSH (sección 7).

### 2.7 Reloj, espacio en disco y privilegios

```bash
timedatectl
df -h /
sudo -v
```

Esperado:

- `System clock synchronized: yes` (importante para claves y certificados).
- Al menos ~1 GB libre en `/`.
- `sudo -v` sin error (tu usuario está en `wheel`).

### 2.8 Resumen del estado inicial esperado

| Comprobación | Comando | Estado esperado |
|---|---|---|
| Es Arch Linux | `grep '^ID=' /etc/os-release` | `ID=arch` |
| Sistema actualizado | `sudo pacman -Syu` | Sin actualizaciones pendientes |
| Interfaz identificada | `ip -brief link` | Interfaz cableada visible |
| Enlace físico | `cat /sys/class/net/enp3s0/carrier` | `1` |
| Velocidad/duplex | `sudo ethtool enp3s0` | `1000Mb/s`, `Full` (o 100 Full) |
| IPv4 del cable | `ip -4 -brief address` | Sin IP o `169.254.x.x` |
| Ruta por defecto | `ip route` | Solo por Wi‑Fi, no por el cable |
| Usuario del servidor | `id ana` | Existe, con home y shell válidos |
| Home seguro | `ls -ld /home/ana` | Sin escritura para grupo/otros |
| SSH sin configurar | `systemctl status sshd` | Inactivo o inexistente |
| Puerto 22 libre | `ss -tlnp \| grep :22` | Sin resultados |
| Firewall identificado | `systemctl is-active ufw firewalld nftables` | Estado conocido |
| Reloj sincronizado | `timedatectl` | `synchronized: yes` |
| Espacio en disco | `df -h /` | Más de 1 GB libre |
| Privilegios | `sudo -v` | Sin errores |

### 2.9 Script de verificación previa (opcional)

Guárdalo como `preflight-ssh.sh`, dale permisos (`chmod +x preflight-ssh.sh`) y
ejecútalo en **cada equipo** pasando la interfaz del cable:

```bash
./preflight-ssh.sh enp3s0
```

```bash
#!/usr/bin/env bash
# Verificación previa a la configuración de SSH por cable directo. Solo lectura.
set -u

IFACE="${1:-}"
ok()   { printf '  [ OK ] %s\n' "$1"; }
warn() { printf '  [WARN] %s\n' "$1"; }
fail() { printf '  [FAIL] %s\n' "$1"; }

echo "== Sistema operativo =="
if grep -q '^ID=arch' /etc/os-release 2>/dev/null; then
    ok "Arch Linux detectado"
else
    fail "No parece Arch Linux (revisa /etc/os-release)"
fi
printf '  Kernel: %s\n' "$(uname -r)"

echo "== Interfaz Ethernet =="
if [ -z "$IFACE" ]; then
    warn "Sin interfaz indicada. Uso: ./preflight-ssh.sh enp3s0"
    ip -brief link | sed 's/^/         /'
elif [ ! -e "/sys/class/net/$IFACE" ]; then
    fail "La interfaz $IFACE no existe"
else
    carrier=$(cat "/sys/class/net/$IFACE/carrier" 2>/dev/null || echo 0)
    if [ "$carrier" = "1" ]; then
        ok "Enlace físico detectado en $IFACE (carrier=1)"
        if command -v ethtool >/dev/null 2>&1; then
            ethtool "$IFACE" 2>/dev/null \
                | grep -E 'Speed|Duplex|Link detected' | sed 's/^/         /'
        fi
    else
        fail "Sin enlace en $IFACE (carrier=0): cable, puerto o NIC"
    fi
    if ip -4 -brief address show dev "$IFACE" | grep -q 'inet '; then
        ok "IPv4 asignada en $IFACE:"
        ip -4 -brief address show dev "$IFACE" | sed 's/^/         /'
    else
        warn "Sin IPv4 en $IFACE (normal antes de asignar la IP estática)"
    fi
fi

echo "== SSH (estado inicial) =="
if pacman -Q openssh >/dev/null 2>&1; then
    warn "openssh ya instalado: $(pacman -Q openssh)"
else
    ok "openssh no instalado (estado limpio)"
fi
if systemctl is-active --quiet sshd.service 2>/dev/null; then
    warn "sshd.service ya está activo"
else
    ok "sshd.service inactivo"
fi
if ss -tln 2>/dev/null | grep -q ':22 '; then
    warn "Algo escucha ya en el puerto 22:"
    ss -tlnp 2>/dev/null | grep ':22 ' | sed 's/^/         /'
else
    ok "Puerto 22 libre"
fi

echo "== Firewall =="
firewall=0
for svc in ufw firewalld nftables iptables; do
    if systemctl is-active --quiet "$svc" 2>/dev/null; then
        warn "Firewall activo: $svc (habrá que abrir el puerto SSH)"
        firewall=1
    fi
done
[ "$firewall" -eq 0 ] && ok "Ningún firewall activo detectado"

echo "== Reloj, disco y privilegios =="
if timedatectl show -p NTPSynchronized --value 2>/dev/null | grep -q yes; then
    ok "Reloj sincronizado"
else
    warn "Reloj no sincronizado (revisa systemd-timesyncd o chrony)"
fi
avail=$(df -Pk / | awk 'NR==2 {print $4}')
if [ "${avail:-0}" -gt 1048576 ]; then
    ok "Espacio libre en /: $((avail / 1024)) MB"
else
    fail "Menos de 1 GB libre en /"
fi
if sudo -n true 2>/dev/null; then
    ok "sudo disponible sin contraseña (o credenciales en caché)"
else
    warn "sudo pedirá contraseña (normal); confirma que estás en el grupo wheel"
fi

echo
echo "Corrige los [FAIL] y entiende los [WARN] antes de continuar."
```

Interpretación:

- `[ OK ]` → el equipo está en el estado esperado.
- `[WARN]` → no bloquea, pero debes entender por qué ocurre.
- `[FAIL]` → **detente y corrígelo** antes de configurar la conexión.

---

## 3. Configurar el enlace directo con IP estática

Hay que configurar **los dos extremos**. Empieza por el servidor y sigue con el
cliente. La IP debe estar en la misma subred y **no debe repetirse**.

### 3.1 Asignación temporal (para probar el cable primero)

Sirve para validar el enlace antes de tocar la configuración permanente. Se
pierde al reiniciar.

**En el servidor:**

```bash
sudo ip link set enp3s0 up
sudo ip addr replace 10.10.10.1/24 dev enp3s0
ip -brief address show enp3s0
```

**En el cliente:**

```bash
sudo ip link set enp3s0 up
sudo ip addr replace 10.10.10.2/24 dev enp3s0
ip -brief address show enp3s0
```

Esperado en cada uno: `inet 10.10.10.1/24` (servidor) y `inet 10.10.10.2/24`
(cliente), ambos con `scope global`.

Prueba inmediata desde el cliente:

```bash
ping -I enp3s0 -c 4 10.10.10.1
```

- **Responde** → el cable y las IPs están bien. Pasa a 3.3 o 3.4 para hacerlo
  permanente.
- **No responde** → ve a la sección 13 antes de persistir nada.

> `-I enp3s0` fuerza a usar el cable. Es importante si el equipo también tiene
> Wi‑Fi, para no probar por la interfaz equivocada.

### 3.2 Si no usas gestor de red

Si tu sistema no tiene NetworkManager ni systemd-networkd gestionando la
interfaz, la asignación temporal de 3.1 es suficiente para esta sesión. Para que
persista tras reiniciar, usa uno de los métodos siguientes.

### 3.3 Opción A: NetworkManager (persistente)

Comprueba qué gestiona la interfaz:

```bash
nmcli device status
nmcli connection show
```

Crea un perfil solo para el cable directo:

```bash
# En el SERVIDOR
sudo nmcli connection add type ethernet ifname enp3s0 con-name direct-ssh \
  ipv4.method manual ipv4.addresses 10.10.10.1/24 \
  ipv4.never-default yes ipv6.method disabled
sudo nmcli connection up direct-ssh
```

```bash
# En el CLIENTE
sudo nmcli connection add type ethernet ifname enp3s0 con-name direct-ssh \
  ipv4.method manual ipv4.addresses 10.10.10.2/24 \
  ipv4.never-default yes ipv6.method disabled
sudo nmcli connection up direct-ssh
```

Verifica:

```bash
nmcli -p connection show direct-ssh
ip -brief address show enp3s0
ip route
```

Esperado: la IP correcta y **ninguna** ruta `default` añadida por `direct-ssh`.
`ipv4.never-default yes` evita que este enlace se convierta en la salida a
Internet y rompa tu Wi‑Fi.

> Si ya existía un perfil para esa interfaz (por ejemplo `Wired connection 1`),
> NetworkManager podría activarlo en su lugar. Revisa `nmcli connection show` y
> desactiva el antiguo (`nmcli connection modify "Wired connection 1"
> connection.autoconnect no`) o reutilízalo en vez de crear uno nuevo.

### 3.4 Opción B: systemd-networkd (persistente)

Úsala si tu sistema ya usa `systemd-networkd` y **no** NetworkManager para esa
interfaz. Crea `/etc/systemd/network/20-direct.network`:

```ini
[Match]
Name=enp3s0

[Network]
Address=10.10.10.1/24
LinkLocalAddressing=no
IPv6AcceptRA=no
```

En el cliente, el mismo archivo con `Address=10.10.10.2/24`.

Activa el servicio:

```bash
sudo systemctl enable --now systemd-networkd
networkctl status enp3s0
```

Esperado: interfaz `routable`/`configured` con la IP indicada.

> **No uses NetworkManager y systemd-networkd a la vez sobre la misma interfaz**:
> se pelearán por ella. Elige uno. Si NetworkManager está activo, o lo desactivas
> (`sudo systemctl disable --now NetworkManager`) o marcas la interfaz como no
> gestionada.

### 3.5 Opción C: modo compartido (solo si quieres dar Internet al cliente)

NetworkManager puede actuar como DHCP + NAT en el cable, sin router:

```bash
# En el SERVIDOR
sudo nmcli connection add type ethernet ifname enp3s0 con-name direct-shared \
  ipv4.method shared ipv6.method disabled
sudo nmcli connection up direct-shared
```

El servidor queda en `10.42.0.1` y el cliente obtiene IP por DHCP. En el cliente:

```bash
sudo nmcli connection add type ethernet ifname enp3s0 con-name direct-dhcp \
  ipv4.method auto ipv6.method disabled
sudo nmcli connection up direct-dhcp
```

Esto **no es necesario para SSH** y añade NAT/DHCP. Si lo usas, la IP del
servidor para conectarte será `10.42.0.1` (compruébalo con `ip -brief address`).

### 3.6 Hacer permanente la configuración y probar tras reiniciar

Con la opción A o B:

```bash
# En ambos equipos
sudo reboot
```

Tras el arranque, en cada equipo:

```bash
ip -brief address show enp3s0     # debe conservar su IP
ping -I enp3s0 -c 4 10.10.10.1    # desde el cliente
```

Si sobrevive al reinicio, el enlace directo está listo.

---

## 4. Verificar la conectividad del enlace

Antes de instalar SSH, confirma que la red directa funciona. Desde el **cliente**:

```bash
# 1. Enlace físico
cat /sys/class/net/enp3s0/carrier
sudo ethtool enp3s0 | grep -E 'Speed|Duplex|Link detected'

# 2. IP y subred
ip -4 -brief address show enp3s0
ip route get 10.10.10.1

# 3. Alcance
ping -I enp3s0 -c 4 10.10.10.1

# 4. Vecino descubierto (ARP)
ip neigh show dev enp3s0
```

Esperado:

| Comprobación | Resultado esperado |
|---|---|
| `carrier` | `1` |
| `ethtool` | `Link detected: yes`, `1000Mb/s`, `Full` |
| `ip route get 10.10.10.1` | `10.10.10.1 dev enp3s0 src 10.10.10.2` |
| `ping` | `4 packets transmitted, 4 received, 0% packet loss` |
| `ip neigh` | `10.10.10.1 ... lladdr ... REACHABLE` |

Notas:

- Si `ip route get` muestra `dev wlan0` en lugar de `enp3s0`, hay un conflicto de
  subred (tu Wi‑Fi usa `10.10.10.x`). Cambia el plan a otra red, por ejemplo
  `10.20.30.0/24`, en ambos equipos.
- Si el ping funciona solo con `-I enp3s0` pero no sin él, revisa `ip route get`:
  la ruta está saliendo por la interfaz equivocada.
- La ausencia de puerta de enlace es **normal y correcta** en este enlace.

Con ping funcionando, la parte de red está resuelta. Ahora sí, SSH.

---

## 5. Instalar OpenSSH en ambos equipos

El paquete `openssh` incluye **cliente y servidor**. Instálalo en los dos:

```bash
sudo pacman -S openssh
```

Verifica:

```bash
ssh -V
/usr/bin/sshd -V
```

> Arch **no habilita SSH por defecto**. Instalar el paquete no inicia el servicio.

---

## 6. Configurar el servidor

Todos estos pasos se ejecutan en el **servidor** (`10.10.10.1`).

### 6.1 Iniciar y habilitar `sshd`

```bash
sudo systemctl enable --now sshd.service
systemctl status sshd.service
```

`sshd` escucha por defecto en **todas las interfaces** (`0.0.0.0` y `::`), así que
no hay que indicarle la del cable.

### 6.2 Verificar que escucha en el puerto 22

```bash
ss -tlnp | grep ':22'
```

Esperado: `LISTEN 0 128 0.0.0.0:22` y `[::]:22`.

> **Activación por socket**: Arch ofrece `sshd.socket`. Úsala solo si la
> necesitas: `sudo systemctl enable --now sshd.socket`. **No habilites
> `sshd.service` y `sshd.socket` a la vez**: compiten por el puerto 22.

### 6.3 Revisar la configuración

El archivo principal es `/etc/ssh/sshd_config`, que en Arch incluye
`/etc/ssh/sshd_config.d/*.conf` al inicio.

Valida siempre antes de recargar:

```bash
sudo sshd -t
```

Sin salida = sintaxis correcta. Recarga:

```bash
sudo systemctl reload sshd.service
```

---

## 7. Abrir el firewall

Elige **una** opción según lo que uses en el servidor.

### 7.1 UFW

```bash
# Permitir SSH solo por el cable directo (más restrictivo)
sudo ufw allow in on enp3s0 to any port 22 proto tcp

# O permitir el puerto 22 en todas las interfaces
sudo ufw allow 22/tcp

sudo ufw status verbose
```

### 7.2 firewalld

```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

Si la interfaz del cable está en otra zona, añade el servicio a esa zona:

```bash
sudo firewall-cmd --permanent --zone=internal --add-service=ssh
sudo firewall-cmd --reload
```

### 7.3 nftables

Añade a tu tabla de entrada (ejemplo; adapta a tu configuración):

```nft
tcp dport 22 accept
```

Recarga:

```bash
sudo systemctl reload nftables
```

### 7.4 iptables

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

> Si cambias el puerto SSH (sección 11), abre **ese** puerto, no el 22.
> Si no tienes firewall activo, este paso no es necesario, pero compruébalo:
> `sudo systemctl status ufw firewalld nftables iptables`.

---

## 8. Primera conexión (usuario y contraseña)

Desde el **cliente**:

```bash
ssh ana@10.10.10.1
```

- La primera vez verás la **huella (fingerprint) de la clave del host** y te
  pedirá confirmar. Verifícala antes de aceptar (8.1).
- Introduce la contraseña de `ana` en el servidor.

Si entras, SSH ya funciona sobre el cable directo.

### 8.1 Verificar la huella del servidor (recomendado)

En el **servidor**:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Compara con lo que muestra el cliente. Si coincide, escribe `yes`. Esto evita
aceptar un equipo impostor (MITM), algo poco probable en un cable directo pero
igual de importante.

### 8.2 Cerrar la sesión

```bash
exit
```

---

## 9. Autenticación por clave SSH

La clave **privada se queda en el cliente**; la **pública se copia al servidor**.

### 9.1 Generar el par de claves (en el cliente)

```bash
ssh-keygen -t ed25519 -a 100 -C "bruno@mi-pc"
```

- `-t ed25519`: algoritmo moderno y seguro (en hardware muy antiguo, usa
  `-t rsa -b 4096`).
- `-a 100`: rondas de derivación (más resistencia a fuerza bruta).
- `-C`: comentario para identificar la clave.

Acepta la ruta por defecto (`~/.ssh/id_ed25519`) y define una **passphrase**
(recomendado). Se crean:

- `~/.ssh/id_ed25519` → **privada** (nunca la compartas).
- `~/.ssh/id_ed25519.pub` → pública (esta se copia).

### 9.2 Copiar la clave pública al servidor

Opción automática:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub ana@10.10.10.1
```

Opción manual:

```bash
# En el cliente
cat ~/.ssh/id_ed25519.pub
```

```bash
# En el servidor: pega la línea completa
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo 'PEGA_AQUI_LA_CLAVE_PUBLICA' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### 9.3 Probar la clave

```bash
ssh -i ~/.ssh/id_ed25519 ana@10.10.10.1
```

Debe pedir la **passphrase de la clave** (si la definiste), no la contraseña del
usuario.

### 9.4 Evitar escribir la passphrase cada vez (opcional)

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Para que sea permanente, añade esas líneas a `~/.bashrc` o `~/.zshrc`, o usa
`keychain`/`gnome-keyring`/`kwallet`.

---

## 10. Archivo de configuración del cliente

Crea o edita `~/.ssh/config` para no repetir IP, usuario y clave:

```sshconfig
Host servidor
    HostName 10.10.10.1
    User ana
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
    # Opcional: forzar la salida por el cable directo
    # BindInterface enp3s0
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

Ajusta permisos (SSH es estricto con esto):

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
```

Ahora basta con:

```bash
ssh servidor
```

`BindInterface` es útil si el equipo tiene Wi‑Fi y quieres garantizar que SSH
salga por el cable. `ServerAliveInterval` evita cortes por inactividad.

---

## 11. Endurecer el servidor

Edita `/etc/ssh/sshd_config` (o un archivo en `/etc/ssh/sshd_config.d/`) en el
**servidor**:

```sshconfig
# Deshabilitar login de root
PermitRootLogin no

# Solo autenticación por clave pública
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no

# Opcional: limitar qué usuarios pueden entrar
AllowUsers ana

# Opcional: cambiar el puerto (elige uno >1024)
# Port 2222
```

> **Muy importante**: antes de desactivar `PasswordAuthentication`, confirma en
> **otra sesión** que la clave funciona. Mantén una sesión SSH abierta mientras
> haces cambios. Si no, podrías quedarte fuera.

Aplicar:

```bash
sudo sshd -t                 # validar sintaxis
sudo systemctl reload sshd   # aplicar sin cortar sesiones existentes
```

### 11.1 Si cambias el puerto

1. Abre el nuevo puerto en el firewall.
2. Añade `Port 2222` en `sshd_config`.
3. Recarga `sshd`.
4. Conéctate con `ssh -p 2222 ana@10.10.10.1`.
5. Solo entonces elimina la regla del puerto 22.

### 11.2 Protección adicional (opcional)

- **fail2ban** para bloquear intentos fallidos:

  ```bash
  sudo pacman -S fail2ban
  sudo systemctl enable --now fail2ban
  ```

- Deshabilitar túneles innecesarios si no los usas (`AllowTcpForwarding no`).
- Mantener el sistema actualizado: `sudo pacman -Syu`.

---

## 12. Opcional: nombre de host sin DNS

En un enlace directo no hay DNS. Tienes dos alternativas.

### 12.1 La más simple: `/etc/hosts`

En el **cliente**, añade una línea a `/etc/hosts`:

```text
10.10.10.1  servidor
```

Y en el **servidor**, si quieres el nombre inverso:

```text
10.10.10.2  cliente
```

Después:

```bash
ping -c 2 servidor
ssh servidor
```

### 12.2 mDNS con Avahi (funciona sin router)

```bash
sudo pacman -S avahi nss-mdns
sudo systemctl enable --now avahi-daemon.service
```

Edita `/etc/nsswitch.conf` y asegúrate de que la línea `hosts` incluya
`mdns_minimal` **antes** de `resolve`/`dns`:

```text
hosts: mymachines mdns_minimal [NOTFOUND=return] resolve [!UNAVAIL=return] files myhostname dns
```

Hazlo en **ambos** equipos y prueba:

```bash
ping -c 2 servidor.local
ssh ana@servidor.local
```

> mDNS funciona en el enlace directo porque usa multicast sobre la interfaz. No
> sustituye a DNS en redes enrutadas, pero aquí no lo necesitas.

---

## 13. Solución de problemas

Diagnostica con **verbose** en el cliente y con los **logs** en el servidor:

```bash
# Cliente
ssh -vvv ana@10.10.10.1

# Servidor
sudo journalctl -u sshd -e
```

| Síntoma | Causa probable | Solución |
|---|---|---|
| `carrier` = `0`, interfaz `NO-CARRIER` | Cable mal insertado, cable roto, puerto/NIC apagada | Reasienta el cable, prueba otro cable/puerto, `sudo ip link set enp3s0 up` |
| El enlace nunca levanta con cable normal | NIC 10/100 antigua sin Auto-MDIX | Usa un cable cruzado (crossover) |
| Enlace a `100Mb/s` en vez de `1000Mb/s` | Cable Cat5 dañado o de 2 pares | Sustituye por Cat5e/Cat6 en buen estado |
| IP `169.254.x.x` en el cable | No hay DHCP y no asignaste IP estática | Configura IP manual (sección 3) |
| `ping` falla pero `carrier=1` | IPs en subredes distintas, firewall o interfaz equivocada | Revisa `ip -4 addr`, usa `ping -I enp3s0`, revisa firewall |
| `ping` funciona solo con `-I` | Ruta saliendo por Wi‑Fi | Cambia de subred el cable o revisa `ip route get` |
| `RTNETLINK answers: File exists` | La IP ya estaba asignada | Usa `ip addr replace` en vez de `add`, o `ip addr flush dev enp3s0` |
| `Connection refused` | `sshd` no corre o escucha en otro puerto | `systemctl status sshd`; `ss -tlnp \| grep :22` |
| `Connection timed out` | Firewall del servidor | Abre el puerto 22/TCP en la interfaz del cable |
| `No route to host` | Interfaz caída o sin IP | Revisa `ip -brief address` y `ip route` |
| `Permission denied (publickey)` | Clave no copiada, permisos malos o usuario incorrecto | Revisa `authorized_keys`, permisos 700/600, `AllowUsers` |
| `Permission denied (password)` | Contraseña mal o login por contraseña deshabilitado | Usa clave o habilita temporalmente `PasswordAuthentication yes` |
| `Host key verification failed` | La clave del host cambió | Verifica y, si es legítimo: `ssh-keygen -R 10.10.10.1` |
| `Too many authentication failures` | Demasiadas claves ofrecidas por el agente | `IdentitiesOnly yes` en `~/.ssh/config` |
| Pide contraseña aunque hay clave | Clave no está en `authorized_keys` o el agente no la ofrece | `ssh-add -l`; `ssh-copy-id` de nuevo; `-i` explícito |
| `ssh servidor` no resuelve | No hay DNS en el enlace directo | Usa la IP, `/etc/hosts` o mDNS (sección 12) |
| Se corta por inactividad | Timeout de la interfaz/equipo | `ServerAliveInterval 60` en el cliente |

### Permisos correctos (causa muy común)

```bash
# Cliente
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub

# Servidor
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

El **home del usuario no debe ser escribible por grupo/otros**:

```bash
chmod g-w,o-w ~
```

---

## 14. Puntos clave para que todo salga bien

1. **Sí se puede con un cable directo**: no necesitas router ni switch. Lo
   imprescindible son **IPs estáticas** en ambos extremos.
2. **Cable normal en Gigabit**: Auto-MDIX negocia el enlace. Solo necesitas
   crossover en hardware 10/100 antiguo sin Auto-MDIX.
3. **Misma subred, IPs distintas**: `10.10.10.1/24` y `10.10.10.2/24`. Nunca la
   misma IP en los dos.
4. **Sin puerta de enlace ni DNS** en la interfaz del cable. Añadirlos puede
   romper la salida a Internet del equipo.
5. **Comprueba el enlace físico primero**: `carrier=1`, `Link detected: yes`,
   `1000Mb/s Full`. Si no hay portadora, SSH no tiene nada que hacer.
6. **Fuerza la interfaz al probar**: `ping -I enp3s0` y `ip route get 10.10.10.1`
   evitan diagnosticar por Wi‑Fi sin darte cuenta.
7. **Configura los dos extremos**: el servidor no funciona si el cliente no tiene
   IP en la misma subred.
8. **Verifica el estado inicial** antes de tocar nada (sección 2): sistema
   actualizado, usuario válido, puerto 22 libre, firewall identificado, reloj
   sincronizado y `sudo` operativo.
9. **Roles claros**: `openssh` en ambos, pero **`sshd` solo en el servidor**.
10. **Servicio activo y escuchando**: `systemctl status sshd` y
    `ss -tlnp | grep :22`.
11. **Firewall abierto en el puerto correcto**, idealmente solo en la interfaz
    del cable.
12. **Usuario correcto**: SSH se conecta a una cuenta concreta
    (`usuario@ip`); debe existir y tener home.
13. **Permisos estrictos**: `~/.ssh` 700, `authorized_keys` 600, clave privada
    600. SSH rechaza claves con permisos laxos.
14. **Clave pública, nunca la privada**: solo `id_ed25519.pub` viaja al servidor.
15. **Prueba antes de endurecer**: valida la clave en otra sesión antes de poner
    `PasswordAuthentication no`. No cierres la sesión que ya funciona.
16. **Valida siempre la config**: `sudo sshd -t` antes de `reload`.
17. **Verifica la huella del host** la primera vez.
18. **Diagnóstico en dos frentes**: `ssh -vvv` en el cliente y
    `journalctl -u sshd -e` en el servidor.
19. **No mezcles `sshd.service` y `sshd.socket`**, ni NetworkManager y
    systemd-networkd sobre la misma interfaz.
20. **Haz la configuración permanente y prueba tras reiniciar**: una IP temporal
    con `ip addr` se pierde al apagar.

---

## 15. Checklist final

**Ambos equipos**

- [ ] Estado inicial verificado (sección 2): sin `[FAIL]` en el script previo.
- [ ] Cable conectado y `carrier=1` en las dos interfaces.
- [ ] IP estática distinta y en la misma subred (`10.10.10.1/24` y `.2/24`).
- [ ] Sin puerta de enlace ni DNS en la interfaz del cable.
- [ ] `ping -I enp3s0 10.10.10.1` con 0% de pérdida desde el cliente.
- [ ] Configuración persistente y comprobada tras reiniciar.

**Servidor**

- [ ] `openssh` instalado y sistema actualizado.
- [ ] `sshd.service` habilitado y activo.
- [ ] Escucha en el puerto esperado (`ss -tlnp`).
- [ ] Firewall permite el puerto SSH en la interfaz del cable.
- [ ] `~/.ssh/authorized_keys` con la clave pública del cliente y permisos 600.
- [ ] `sshd -t` sin errores tras cada cambio.
- [ ] Opcional: `PasswordAuthentication no`, `PermitRootLogin no`, `AllowUsers`.

**Cliente**

- [ ] `openssh` instalado.
- [ ] Par de claves generado (`~/.ssh/id_ed25519` + `.pub`).
- [ ] Clave pública copiada con `ssh-copy-id`.
- [ ] Permisos 700/600 correctos.
- [ ] Entrada en `~/.ssh/config` (alias, usuario, IP, clave).
- [ ] Conexión probada: `ssh servidor`.

**Prueba de éxito**

```bash
ssh servidor 'echo "SSH OK en $(hostname) como $(whoami)"'
```

Si ves el mensaje con el nombre del servidor y tu usuario, la conexión SSH por
cable directo entre ambos equipos está funcionando.
