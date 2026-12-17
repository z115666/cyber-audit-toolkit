# 📡 Auditoría Pasiva Wi-Fi (Kali Linux) y Hardening de Routers SOHO

Guía rápida de referencia basada en auditoría defensiva real sobre router doméstico (**ASUS RT-AC68U**) usando adaptador USB dedicado (**Netgear Nighthawk A9000**, chipset MediaTek `mt7925u`) en Kali Linux.

---

## 1. Comandos de Auditoría Pasiva en Kali Linux

```bash
# 1. Verificar adaptador USB, interfaz inalámbrica y kernel
lsusb
iw dev
uname -r

# 2. Escaneo pasivo rápido en modo managed (canales, señal y seguridad)
nmcli -f BSSID,SSID,MODE,CHAN,SIGNAL,SECURITY dev wifi list

# 3. Inspeccionar elemento RSN (cifrado CCMP y PMF / IEEE 802.11w)
# Sustituir AA:BB:CC:DD:EE por el prefijo BSSID de tu router
sudo iw dev wlan0 scan | awk '/^BSS aa:bb:cc:dd:ee/{p=1} /^BSS / && !/aa:bb:cc:dd:ee/{p=0} p && /BSS |signal:|SSID:|RSN:|Group cipher|Pairwise|Authentication|Capabilities:/'
# Evidencia esperada tras activar PMF: "MFP-capable (0x008c)" + "CCMP"

# 4. Activar modo monitor para captura pasiva de balizas
sudo airmon-ng check kill
sudo airmon-ng start wlan0
iw dev

# 5. Escaneo pasivo de balizas en 2.4 y 5 GHz + estado WPS
sudo airodump-ng --band abg --wps wlan0mon

# 6. Escaneo pasivo focalizado en un canal específico (ej. canal 6)
sudo airodump-ng -c 6 --wps wlan0mon

# 7. Restaurar interfaz a modo estación
sudo airmon-ng stop wlan0mon
sudo systemctl start NetworkManager
```

---

## 2. Checklist de Hardening para Router Doméstico (SOHO)

- [ ] **Cifrado Wi-Fi:** WPA3-Personal (SAE) si el hardware lo soporta; en su defecto, **WPA2-Personal + AES (CCMP)** descartando TKIP/WEP.
- [ ] **PMF (IEEE 802.11w):** activar *Fotogramas de administración protegidos* en modo **Capaz** (o **Requerido** si todos los clientes son modernos) para mitigar ataques *deauth* y *Evil Twin*.
- [ ] **Claves WPA-PSK:** independientes por banda (2.4 GHz y 5 GHz), >25 caracteres y alta entropía.
- [ ] **Espectro 2.4 GHz:** canal fijo no solapado (**1, 6 u 11**), ancho **20 MHz** y deshabilitar tasas legadas **802.11b**.
- [ ] **WPS:** **Deshabilitado (OFF)** y verificado desde Kali (`WPS 0.0` o columna vacía).
- [ ] **Potencia de transmisión (Tx Power):** reducir al mínimo funcional (ej. *Balance*) para acotar la huella radioeléctrica fuera de la vivienda.
- [ ] **Panel de administración:** cambiar usuario por defecto (`admin`), contraseña robusta, *captcha* activo, cierre de sesión en ≤10 min, **solo HTTPS** (comprobar rechazo de HTTP `:80`), **Acceso Web desde WAN deshabilitado**, Telnet y SSH desactivados.
- [ ] **Parches y Firewall:** última versión oficial de firmware + actualización automática nocturna + Firewall IPv4/IPv6 activo + Protección DoS + Respuesta a Ping WAN desactivada.
- [ ] **Riesgo residual a evaluar:** UPnP (sustituir por reglas manuales o VLAN dedicada si hay consolas/gaming), segmentación de red de invitados/IoT y DNS-over-TLS (DoT).
