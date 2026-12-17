# 🌐 Herramientas de Análisis y Auditoría de Seguridad Web

Selección de plataformas online y herramientas de escritorio/CLI para evaluar configuraciones TLS, cabeceras HTTP de seguridad, exposición DNS y vulnerabilidades OWASP sobre activos propios o autorizados.

---

## 1. Auditoría de Transporte TLS, Cabeceras HTTP y DNS

| Herramienta | URL | Qué analiza |
|---|---|---|
| **Qualys SSL Labs** | `https://www.ssllabs.com/ssltest/` | Calificación A+ a F de servidores TLS, cadena de certificados, PFS, suites y vulnerabilidades |
| **SecurityHeaders.com** | `https://securityheaders.com/` | Cabeceras HTTP defensivas: `CSP`, `HSTS`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` |
| **MDN HTTP Observatory** | `https://developer.mozilla.org/en-US/observatory` | Evaluación integral de cabeceras, cookies (`Secure`, `HttpOnly`, `SameSite`) y TLS |
| **HSTS Preload Check** | `https://hstspreload.org/` | Comprueba si un dominio cumple requisitos para lista de precarga HSTS |
| **DNSViz** | `https://dnsviz.net/` | Visualización y diagnóstico criptográfico de la cadena DNSSEC |
| **crt.sh** | `https://crt.sh/` | Búsqueda en logs públicos de *Certificate Transparency* (descubrimiento pasivo de subdominios) |
| **CSP Evaluator (Google)** | `https://csp-evaluator.withgoogle.com/` | Detecta debilidades y posibles bypasses en políticas *Content-Security-Policy* |

---

## 2. Herramientas de Análisis Web en Laboratorio (Kali / Local)

| Herramienta | Categoría | Uso principal |
|---|---|---|
| **OWASP ZAP** | Proxy / DAST | Interceptación HTTP(S), escaneo pasivo/activo y pruebas OWASP Top 10 |
| **Burp Suite Community** | Proxy / Auditoría | Inspección manual de peticiones/respuestas, Repeater, Decoder |
| **testssl.sh** | CLI TLS | Auditoría local/interna de protocolos, cifrados y fallos TLS desde terminal |
| **Nmap (`ssl-enum-ciphers`)** | Red / Recon | Enumeración de versiones TLS y suites aceptadas en puertos internos |
| **Nikto / WhatWeb** | Recon Web | Identificación de tecnologías, versiones expuestas y cabeceras faltantes |
| **Wireshark / tshark** | Análisis de paquetes | Inspección de *handshakes* TLS, verificación de SNI/ECH y consultas DNS |

### Comandos rápidos de inspección TLS/HTTP desde terminal

```bash
# Comprobar cabeceras HTTP de seguridad
curl -sI https://ejemplo.com | grep -iE "strict-transport|content-security|x-frame|x-content-type|referrer-policy|permissions-policy"

# Verificar versión TLS y certificado negociado con OpenSSL
openssl s_client -connect ejemplo.com:443 -servername ejemplo.com -tls1_3 </dev/null 2>/dev/null | grep -E "Protocol|Cipher|Verify return code"
```
