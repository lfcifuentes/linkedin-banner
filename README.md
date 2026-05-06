# LinkedIn Banner — Luis Fernando Cifuentes

Banner de perfil de LinkedIn diseñado en HTML/CSS puro, con estética de terminal y arquitectura de microservicios.

## Vista previa

El banner tiene dimensiones de **1660 × 396 px** y está construido en un solo archivo `index.html`.

## Características

- **Fondo oscuro** (`#0a0e1a`) con grid sutil y efectos de glow
- **Zona segura** en el lado izquierdo (320 × 180 px) para que la foto de perfil no tape el contenido
- **Fade lateral** que integra visualmente la foto de perfil con el banner
- **Sección izquierda:**
  - Nombre y título (`Senior Backend Engineer`)
  - Pills de tecnologías: Go, Kubernetes, Redis, Event-Driven, PostgreSQL, Docker, AWS, Microservices
  - Simulación de terminal con cursor parpadeante animado
- **Sección derecha:**
  - Diagrama de arquitectura de microservicios (API Gateway → Auth/User Service → Queue → DBs)

## Tecnologías mostradas

`Go` · `Kubernetes` · `Redis` · `Event-Driven` · `PostgreSQL` · `Docker` · `AWS` · `Microservices`

## Uso

1. Abrir `index.html` en un navegador.
2. Capturar pantalla con dimensiones exactas de **1660 × 396 px**.
3. Subir la imagen a LinkedIn en *Editar perfil → Imagen de portada*.

> **Tip:** Usa la extensión de Chrome [GoFullPage](https://gofullpage.com/) o las DevTools (Device Mode con dimensiones fijas) para capturar el banner en las dimensiones correctas.

## Personalización

| Elemento | Dónde editarlo |
|---|---|
| Nombre y rol | `.name` y `.role` en el HTML |
| Pills de tecnologías | Lista de `.pill` en el HTML |
| Líneas de terminal | Divs `.output` en el HTML |
| Colores principales | Variables de color en el CSS (`#3483fa`, `#00d296`) |
| Diagrama de arquitectura | Divs `.node` en la sección `.right` |

## Estructura

```
index.html   ← todo el diseño en un único archivo (HTML + CSS inline)
```
