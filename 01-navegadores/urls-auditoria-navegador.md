# 🧪 Batería de URLs y Tests de Auditoría de Navegadores

Colección de plataformas y endpoints públicos de referencia para comprobar empíricamente la seguridad, privacidad y resiliencia criptográfica de cualquier navegador web (escritorio o móvil).

---

## 1. TLS, Certificados PKI y Modo Solo-HTTPS (`badssl.com`)

| Prueba | URL | Resultado esperado en navegador seguro |
|---|---|---|
| Bloqueo TLS 1.0 (deprecado RFC 8996) | `https://tls-v1-0.badssl.com:1010/` | Conexión rechazada (`SSL_ERROR_UNSUPPORTED_VERSION`) |
| Bloqueo TLS 1.1 (deprecado RFC 8996) | `https://tls-v1-1.badssl.com:1011/` | Conexión rechazada |
| Certificado caducado | `https://expired.badssl.com/` | Bloqueo (`SEC_ERROR_EXPIRED_CERTIFICATE`) |
| Certificado revocado (OCSP/CRL) | `https://revoked.badssl.com/` | Bloqueo (`SEC_ERROR_REVOKED_CERTIFICATE`) |
| Certificado autofirmado | `https://self-signed.badssl.com/` | Alerta grave / bloqueo |
| Nombre de host incorrecto | `https://wrong.host.badssl.com/` | Bloqueo por discrepancia CN/SAN |
| Cifrado débil (RC4 / 3DES / NULL) | `https://rc4.badssl.com/` · `https://3des.badssl.com/` | Conexión rechazada |
| Contenido mixto activo | `https://mixed-script.badssl.com/` | Script HTTP bloqueado por el navegador |
| Tráfico HTTP en claro (Modo solo-HTTPS) | `http://http.badssl.com/` | Intercepción previa (*Sitio seguro no disponible*) |
| Panel completo de pruebas BadSSL | `https://badssl.com/` | Revisar toda la matriz rojo/verde |

---

## 2. DNS Cifrado (DoH/DoT), DNSSEC, TLS 1.3 y ECH (SNI cifrado)

| Prueba | URL | Qué verifica |
|---|---|---|
| **Cloudflare Browsing Security Check** | `https://www.cloudflare.com/ssl/encrypted-sni/` | 4/4: Secure DNS (DoH/DoT), DNSSEC, TLS 1.3 y Secure SNI (ECH) |
| **DNS Leak Test** | `https://www.dnsleaktest.com/` | Comprueba si tus consultas DNS se filtran al ISP fuera de tu DoH/VPN |
| **BrowserLeaks DNS** | `https://browserleaks.com/dns` | Servidores DNS visibles y soporte EDNS |
| **How's My SSL** | `https://www.howsmyssl.com/` | Versión TLS negociada, suites de cifrado, compresión y tickets |
| **SSL Labs Client Test** | `https://clienttest.ssllabs.com:8443/ssltest/viewMyClient.html` | Análisis exhaustivo de protocolos, suites AEAD y vulnerabilidades del cliente TLS |
| **Cloudflare ECH Check** | `https://defo.ie/ech-check.php` | Validación técnica detallada de *Encrypted Client Hello* |

---

## 3. Fugas de IP (WebRTC) y Red

| Prueba | URL | Resultado esperado |
|---|---|---|
| **BrowserLeaks WebRTC** | `https://browserleaks.com/webrtc` | `RTCPeerConnection: False` / `WebRTC Leak Test: No Leak` |
| **BrowserLeaks IP** | `https://browserleaks.com/ip` | Verificar IP pública, geolocalización y cabeceras HTTP expuestas |
| **IPLEAK.net** | `https://ipleak.net/` | Detección combinada de fugas IPv4/IPv6, WebRTC y DNS |

---

## 4. Rastreadores, Anuncios y *Fingerprinting* (Huella Digital)

| Prueba | URL | Qué mide |
|---|---|---|
| **EFF Cover Your Tracks** | `https://coveryourtracks.eff.org/` | Bloqueo de rastreadores + entropía en bits ($H = \log_2 N$) |
| **AmIUnique** | `https://amiunique.org/` | Comparativa de unicidad de tu huella digital frente a millones de navegadores |
| **CreepJS** | `https://abrahamjuliot.github.io/creepjs/` | Auditoría avanzada de *fingerprinting* (Canvas, WebGL, Audio, Fonts, Workers, Lying APIs) |
| **BrowserLeaks Canvas / WebGL / Fonts** | `https://browserleaks.com/canvas` · `/webgl` · `/fonts` | Inspección individual de vectores de huella digital |
| **AdBlock Tester** | `https://adblock-tester.com/` | Eficacia de bloqueo de rastreadores, banners y scripts analíticos |
| **Can You Block It** | `https://canyoublockit.com/` | Pruebas extremas de bloqueo de pop-ups y redirecciones |

---

## 5. Seguridad del Motor, Aislamiento y Descargas

| Prueba | URL | Qué verifica |
|---|---|---|
| **EICAR Anti-Malware Test** | `https://www.eicar.org/download-anti-malware-testfile/` | Cadena inofensiva estándar para verificar el bloqueo de descargas peligrosas |
| **Google Safe Browsing Tests** | `https://testsafebrowsing.appspot.com/` | Simulación segura de phishing, malware y descargas no deseadas |
| **PrivacyTests.org** | `https://privacytests.org/` | Benchmark comparativo actualizado de privacidad entre navegadores (escritorio y móvil) |
