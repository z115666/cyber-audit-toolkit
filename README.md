# 🛡️ Cyber Audit Toolkit

Repositorio personal de **auditoría defensiva, *hardening* y verificación técnica** orientado a la práctica diaria como estudiante de **Grado en Ingeniería de la Ciberseguridad (UNIR)** y ciberanalista.

Aquí centralizo checklists reproducibles, baterías de pruebas en vivo (navegadores, protocolos TLS/DNS, análisis web), comandos de auditoría pasiva en Kali Linux y guías de higiene de metadatos (OpSec), además de borradores técnicos para mi blog.

> **Aviso de uso responsable:** Todas las herramientas, comandos y URLs recopiladas en este repositorio tienen fines exclusivamente **defensivos, educativos y de auditoría sobre entornos propios o autorizados**.

---

## 📂 Estructura del repositorio

| Módulo | Contenido principal | Enlace |
|---|---|---|
| **01 · Navegadores** | Batería de URLs de auditoría + guías de *hardening* para Firefox, Brave y Tor Browser | [01-navegadores/](01-navegadores/) |
| **02 · Redes Inalámbricas** | Auditoría pasiva Wi-Fi desde Kali (`nmcli`, `iw`, `airmon-ng`, `airodump-ng`) + checklist de router SOHO | [02-redes-inalambricas/](02-redes-inalambricas/) |
| **03 · Análisis Web** | Herramientas de auditoría HTTP/TLS, cabeceras de seguridad, OWASP y diagnóstico web | [03-analisis-web/](03-analisis-web/) |
| **04 · OpSec y Metadatos** | Inspección y eliminación de metadatos en PDF, DOCX e imágenes (`exiftool`, `pdfinfo`, `mat2`) | [04-opsec-metadatos/](04-opsec-metadatos/) |
| **Blog** | Artículos técnicos listos para publicar con casos reales de laboratorio | [blog/](blog/) |

---

## ⚡ Inicio rápido: auditar un navegador en 3 minutos

1. **Protocolos obsoletos y certificados PKI:** probar `https://tls-v1-0.badssl.com:1010/`, `https://expired.badssl.com/` y `http://http.badssl.com/`.
2. **Transporte cifrado (DoH, DNSSEC, TLS 1.3 y ECH):** ejecutar [Cloudflare Browsing Experience Security Check](https://www.cloudflare.com/ssl/encrypted-sni/) buscando **4/4**.
3. **Fugas de IP por WebRTC:** comprobar [BrowserLeaks WebRTC](https://browserleaks.com/webrtc) buscando **`No Leak`**.
4. **Rastreadores y entropía (*fingerprinting*):** evaluar en [EFF Cover Your Tracks](https://coveryourtracks.eff.org/).

Consulta la batería completa en [`01-navegadores/urls-auditoria-navegador.md`](01-navegadores/urls-auditoria-navegador.md).

---

## 🎯 Filosofía de trabajo

1. **Nunca asumir «seguro por defecto»:** validar cada control con evidencias reproducibles.
2. **Tríada CIA + OpSec:** proteger Confidencialidad, Integridad y Disponibilidad sin exfiltrar metadatos del equipo en informes o evidencias.
3. **Ciclo continuo (PDCA):** planificar, aplicar, verificar empíricamente y mantener al día.
