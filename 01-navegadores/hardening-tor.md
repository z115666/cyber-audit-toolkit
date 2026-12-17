# 🧅 Guía de Seguridad y Uniformidad: Tor Browser

A diferencia de Firefox o Brave —donde el endurecimiento busca personalizar controles—, en **Tor Browser** la protección contra *fingerprinting* se basa en la **uniformidad del conjunto de anonimato**: parecerte exactamente a todos los demás usuarios de Tor.

---

## 1. Por qué Tor puede dar ~17 bits de entropía en Cover Your Tracks

En una prueba real en laboratorio, Tor Browser registró **17,26 bits** de información identificativa a pesar de tener `Canvas`, `WebGL` y `Fuentes` aleatorizados (`randomized`). ¿De dónde venía casi toda esa unicidad?

| Vector observado | Valor en el test | Entropía aportada | Causa |
|---|---|---|---|
| `HTTP_ACCEPT` Headers | `es-ES,es;q=0.9,en-US;q=0.8` | **8,09 bits** | Idioma del navegador en español en lugar de `en-US` |
| `Language` | `es-ES` | **5,77 bits** | Muy pocos usuarios de Tor navegan con locale español |
| `Screen Size` | `1400x900x24` | **5,78 bits** | Ventana redimensionada fuera del tamaño estándar |

---

## 2. Reglas de oro para minimizar la huella en Tor Browser

1. **Usar el idioma inglés (`en-US`):** en `Ajustes → General → Idioma` (o descargando la versión `en-US` de Tor Browser) y mantener *Solicitar versiones en inglés de las páginas web*.
2. **NO maximizar ni redimensionar la ventana:** respetar el tamaño inicial y el *letterboxing* de Tor.
3. **NO instalar extensiones adicionales:** ni siquiera bloqueadores extra; añadir extensiones rompe la uniformidad y te vuelve único.
4. **Subir el Nivel de Seguridad** (icono del escudo junto a la barra de direcciones):
   - **Más seguro (*Safer*):** desactiva JavaScript en sitios no HTTPS, desactiva ciertas fuentes/símbolos matemáticos y pone HTML5/audio en *clic para reproducir*.
   - **El más seguro (*Safest*):** desactiva JavaScript en **todos** los sitios (ideal para investigación/OSINT de alto riesgo).
5. **No abrir documentos descargados con conexión activa** ni mezclar identidades personales (correos, redes sociales) con sesiones de Tor.
