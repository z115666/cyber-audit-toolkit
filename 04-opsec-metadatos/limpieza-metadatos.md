# 🧹 OpSec: Auditoría y Limpieza de Metadatos en Documentos

Antes de entregar un informe técnico, subir un PDF a un portal o compartir capturas en un blog/repositorio, es fundamental comprobar y eliminar metadatos que puedan exfiltrar **nombre de usuario del equipo, rutas locales, software usado, versión del SO o geolocalización**.

---

## 1. Inspección de metadatos (Kali / Linux / Windows)

```bash
# Inspeccionar metadatos en cualquier archivo (PDF, DOCX, PNG, JPG)
exiftool documento.pdf

# Inspeccionar diccionario /Info de un PDF
pdfinfo documento.pdf

# Buscar rastros de rutas locales o nombres de usuario dentro de un PDF
strings documento.pdf | grep -iE "Creator|Producer|Author|Users|DESKTOP|C:\\"
```

---

## 2. Limpieza de metadatos

### En Linux / Kali (recomendado)
```bash
# Opción 1: mat2 (Metadata Anonymisation Toolkit) — soporta PDF, DOCX, PNG, JPG
mat2 documento.pdf
# Genera documento.cleaned.pdf completamente limpio

# Opción 2: exiftool en imágenes (borra todos los metadatos EXIF/IPTC/XMP)
exiftool -all= -overwrite_original captura.png

# Opción 3: exiftool + qpdf para PDF (limpieza real y reescritura de xref)
exiftool -all= documento.pdf
qpdf --linearize documento.pdf documento_limpio.pdf
```

### En Microsoft Word (Windows)
1. **Archivo → Información → Comprobar si hay problemas → Inspeccionar documento**.
2. Marcar **Propiedades del documento e información personal** → **Inspeccionar** → **Quitar todo**.
3. Guardar el documento (evitar volver a guardarlo sin revisar si Word reinyecta el campo *Autor*).

---

## 3. Checklist rápido de OpSec para capturas de pantalla

- [ ] Censurar **IP pública**, direcciones MAC sensibles, dominios DDNS y rutas con usuario del sistema.
- [ ] Censurar **contraseñas**, claves WPA-PSK, tokens de sesión y PIN de WPS.
- [ ] Recortar la barra de marcadores y pestañas abiertas del navegador antes de publicar capturas.
- [ ] Pasar `exiftool` / `pdfinfo` al archivo final antes de enviarlo o subirlo a GitHub.
