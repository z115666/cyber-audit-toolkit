# 🦊 Guía de Hardening: Mozilla Firefox

Checklist técnica aplicada y verificada en **Mozilla Firefox 162.0.1 (64-bit)** con resultado **4/4 en Cloudflare**, **No Leak en WebRTC** y bloqueo verificado de TLS 1.0, certificados caducados y HTTP en claro.

---

## 1. Ajustes en Interfaz Gráfica (`about:preferences#privacy`)

- [ ] **Actualizaciones:** `Menú → Ayuda → Acerca de Firefox` → confirmar última versión estable.
- [ ] **Protección mejorada contra el rastreo:** cambiar de *Estándar* a **Estricto** (activa *Total Cookie Protection*, bloqueo de criptomineros y recolectores de huella conocidos).
- [ ] **Cookies y datos del sitio:** marcar **Borrar cookies y datos del sitio cada vez que se cierre Firefox**.
- [ ] **Preferencias de privacidad (GPC):** marcar **Decir a los sitios web que no vendan ni compartan mis datos**.
- [ ] **Contraseñas:** desmarcar *Preguntar para guardar contraseñas* y *Autocompletar*. Delegar en gestor dedicado cifrado (**KeePassXC** o **Bitwarden**).
- [ ] **Historial:** *Personalizar historial* → marcar **Limpiar el historial cuando Firefox se cierre**.
- [ ] **Permisos (Mínimo privilegio):** bloquear nuevas solicitudes de **Ubicación**, **Cámara**, **Micrófono** y **Notificaciones**. Mantener bloqueo de ventanas emergentes y advertencia de instalación de extensiones.
- [ ] **Telemetría:** en *Recopilación y uso de datos de Firefox*, **desmarcar todas las casillas**.
- [ ] **DNS sobre HTTPS (DoH):** modo **Personalizado** → **Cloudflare** (`1.1.1.1`) o **Quad9** (`https://dns.quad9.net/dns-query`) + marcar *Avisarme siempre si el DNS seguro no está disponible*.
- [ ] **Modo solo-HTTPS:** **Activar el modo solo-HTTPS en todas las ventanas**.
- [ ] **Contenido engañoso y software peligroso:** mantener las 3 casillas activas.
- [ ] **Certificados:** revisar si algún antivirus local inyecta un certificado raíz de inspección TLS (*«Una aplicación o servicio puede ver el tráfico cifrado»*).

---

## 2. Endurecimiento Criptográfico y Antifugas (`about:config`)

| Preferencia | Valor recomendado | Objetivo técnico |
|---|---|---|
| `security.tls.version.min` | `3` | Exige TLS 1.2 mínimo (bloquea SSL 3.0, TLS 1.0 y TLS 1.1) |
| `security.tls.version.max` | `4` | Habilita TLS 1.3 |
| `security.tls.version.enable-deprecated` | `false` | Impide rehabilitar protocolos deprecados |
| `security.OCSP.require` | `true` | OCSP *hard-fail*: rechaza certificados si falla la comprobación de revocación |
| `network.dns.echconfig.enabled` | `true` | Activa **ECH (Encrypted Client Hello)** para cifrar el SNI en TLS 1.3 |
| `media.peerconnection.enabled` | `false` | Desactiva WebRTC por completo (evita fugas de IP local/pública) |
| `privacy.resistFingerprinting` | `true` | Aleatoriza Canvas/WebGL y reduce vectores de huella digital |

---

## 3. Extensiones recomendadas (política mínima)

- **uBlock Origin:** filtrado avanzado de rastreadores, malvertising y scripts maliciosos.
- **Perfiles aislados (`about:profiles`)** o **Firefox Multi-Account Containers:** separar banca/trabajo, navegación general y laboratorio.
