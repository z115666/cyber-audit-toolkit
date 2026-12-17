# 🦁 Guía de Hardening: Brave Browser (de 2/4 a 4/4 en Cloudflare)

Brave ofrece una base excelente de privacidad de fábrica (*Shields*), pero en su configuración predeterminada suele fallar en **Secure DNS (DoH)** y **Secure SNI (ECH)** en el test de Cloudflare (**2/4**). Con estos pasos lo subes a **4/4** y cierras fugas de WebRTC.

---

## 1. Activar DNS Seguro (DoH) y pasar a 4/4 en Cloudflare

1. Ve a `brave://settings/security`.
2. Activa **Usar DNS seguro**.
3. Cambia de *Con tu proveedor de servicios actual* a **Personalizado** y elige **Cloudflare (1.1.1.1)** o **Quad9**.
4. *(Clave para ECH)*: para que Chromium/Brave negocie **Encrypted Client Hello (ECH)** es imprescindible tener **DoH activado**, ya que las claves públicas ECH se obtienen mediante registros DNS `HTTPS`.
5. Verifica en `brave://flags` buscando `Encrypted ClientHello` (`#encrypted-client-hello`) que esté en **Enabled** (o *Default* en versiones modernas con DoH activo) y reinicia Brave.
6. Vuelve a ejecutar `https://www.cloudflare.com/ssl/encrypted-sni/` → ahora debe dar **4/4**.

---

## 2. Endurecer Brave Shields (`brave://settings/shields`)

- [ ] **Bloquear rastreadores y anuncios:** subir de *Estándar* a **Agresivo**.
- [ ] **Actualizar conexiones a HTTPS:** **Estricto** (bloquea HTTP en claro).
- [ ] **Bloquear cookies:** **Bloquear cookies entre sitios** (o todas si es perfil de auditoría).
- [ ] **Bloquear huella digital (*Fingerprinting*):** **Estricto** (o *Estándar* si alguna web legítima rompe).
- [ ] **Olvidarme cuando cierre este sitio:** activar para limpiar cookies/almacenamiento al cerrar dominios.

---

## 3. Cerrar Fugas WebRTC y Reducir Superficie (`brave://settings/privacy`)

- [ ] **Política de manejo de IP de WebRTC:** seleccionar **Deshabilitar UDP sin proxy** *(evita fugas de IP local y real en `browserleaks.com/webrtc`)*.
- [ ] **Borrar datos de navegación → Al salir:** marcar historial, cookies, caché y datos de sitios.
- [ ] **Telemetría / Diagnósticos:** desactivar envío automático de informes de fallos, analíticas privadas de uso (P3A) y encuestas.
- [ ] **Servicios prescindibles:** desactivar **Brave Rewards**, **Brave Wallet**, **Brave News** y **Leo AI** si no se utilizan (principio de mínima superficie de ataque).
- [ ] **Contraseñas:** desactivar el guardado automático en `brave://settings/passwords` y usar gestor dedicado (**KeePassXC** / **Bitwarden**).
