# Cómo auditar y endurecer tu navegador web paso a paso (y por qué tu navegador «seguro» puede estar fallando el test de Cloudflare)

> *Borrador técnico listo para publicar en blog de ciberseguridad.*

Cuando hablamos de ciberseguridad personal, solemos pensar en antivirus, cortafuegos o contraseñas robustas, pero rara vez auditamos la herramienta que usamos el 90 % del tiempo: **el navegador web**.

Incluso quienes ya utilizamos navegadores enfocados en privacidad solemos dar por hecho que «vienen seguros de fábrica». Sin embargo, al someter mi navegador habitual (**Brave** sin endurecimiento adicional) al test de seguridad de transporte de **Cloudflare** (`cloudflare.com/ssl/encrypted-sni/`), me llevé una sorpresa: **solo superó 2 de 4 pruebas**.

- **DNSSEC:** ✓
- **TLS 1.3:** ✓
- **Secure DNS (DoH):** `?` *(no verificado)*
- **Secure SNI (ECH):** `✗` *(cualquier observador en la red podía ver a qué dominio exacto conectaba)*

---

## El problema invisible: DNS en claro y SNI sin cifrar

Aunque navegues por **HTTPS con TLS 1.3**, si tus consultas DNS viajan sin cifrar por UDP/53 o si tu navegador no negocia **ECH (*Encrypted Client Hello*)**, tanto tu operador (ISP) como un atacante en una red Wi-Fi pública siguen viendo exactamente qué dominios visitas.

### Qué protocolos debemos exigir (y cuáles bloquear)
- **Sí:** TLS 1.3 (RFC 8446), TLS 1.2 solo con suites AEAD + PFS, Modo solo-HTTPS + HSTS, **DNS-over-HTTPS (DoH)** + DNSSEC, **ECH** y **OCSP estricto**.
- **No:** HTTP en claro, SSL 2.0/3.0, TLS 1.0/1.1 (deprecados en RFC 8996), DNS UDP/53 sin cifrar, FTP en claro y WebRTC sin restricción de IP.

---

## Endureciendo Mozilla Firefox hasta sacar 4/4

Configurando **Mozilla Firefox** (interfaz de privacidad + `about:config`):

1. **Privacidad estricta:** Protección antirrastreo en **Estricto**, borrado de cookies e historial al cerrar, señal **GPC** activa, guardado local de contraseñas desactivado (delegado a KeePassXC/Bitwarden), permisos de ubicación/cámara/micrófono bloqueados por defecto y telemetría a cero.
2. **Transporte cifrado:** **DNS sobre HTTPS** en modo personalizado con Cloudflare (`1.1.1.1`) + **Modo solo-HTTPS en todas las ventanas**.
3. **Ajuste fino en `about:config`:**
   - `security.tls.version.min = 3` y `max = 4` (solo TLS 1.2 / 1.3).
   - `security.OCSP.require = true` (revocación estricta *hard-fail*).
   - `network.dns.echconfig.enabled = true` (SNI cifrado con ECH).
   - `media.peerconnection.enabled = false` (adiós fugas de IP por WebRTC).
   - `privacy.resistFingerprinting = true`.

---

## Validación empírica: de 2/4 a 4/4

Al volver a pasar la batería de pruebas técnicas sobre Firefox endurecido:

| Prueba | Plataforma | Resultado |
|---|---|---|
| Bloqueo TLS 1.0 | `tls-v1-0.badssl.com:1010` | Conexión rechazada ✓ |
| Certificado caducado | `expired.badssl.com` | Bloqueado (`SEC_ERROR_EXPIRED_CERTIFICATE`) ✓ |
| HTTP en claro | `http://http.badssl.com` | Interceptado por Modo solo-HTTPS ✓ |
| Transporte y privacidad | `cloudflare.com/ssl/encrypted-sni/` | **4/4** (Secure DNS, DNSSEC, TLS 1.3, ECH) ✓ |
| Fuga de IP WebRTC | `browserleaks.com/webrtc` | **`No Leak`** (`RTCPeerConnection: False`) ✓ |
| Rastreadores | `coveryourtracks.eff.org` | Protección fuerte contra rastreo web ✓ |

---

## Conclusión

La lección más valiosa de este laboratorio es una regla básica de la ingeniería de ciberseguridad: **nunca asumas que una herramienta está bien configurada hasta que la hayas verificado con pruebas reproducibles**.

Puedes consultar la batería completa de URLs de auditoría y las checklists para Firefox, Brave y Tor en mi repositorio [`cyber-audit-toolkit`](../README.md).
