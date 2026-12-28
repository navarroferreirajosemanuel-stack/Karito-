# Memorias 2026 — Guía rápida para probar y personalizar

Esta carpeta contiene la aplicación web completa y lista para abrir, **sin modificar** tu carpeta original `KARITOO`.

## Cómo probarla en local

### Opción 1: Python (sin instalar nada extra)
Abre PowerShell o Terminal dentro de esta carpeta (`C:\Users\ASUS\Pictures\karol\memorias-2026`) y ejecuta:

```bash
python -m http.server 8000
```

Luego abre en tu navegador:
- **PC:** http://localhost:8000
- **Celular (mismo Wi-Fi):** `http://<IP-DE-TU-PC>:8000` (puedes ver tu IP con `ipconfig` en Windows).

### Opción 2: VS Code Live Server
Abre la carpeta `memorias-2026` en VS Code, haz clic derecho en `index.html` y selecciona **Open with Live Server**.

## Estructura
- `index.html` — Aplicación completa (HTML + CSS + JavaScript limpios).
- `media/musica.mp3` — Banda sonora (*Rises the Moon — piano version*).
- `media/fotos/` — 24 fotos únicas (`foto-01.jpg` a `foto-24.jpg`). Se omitieron 2 copias exactas duplicadas detectadas en la carpeta original.
- `media/videos/` — 29 videos únicos (`video-01.mp4` a `video-29.mp4`).

## Cómo personalizar
Dentro de `index.html`, busca `CONFIG` y `MEMORIES` en la sección `<script>`:
- Cambia `CONFIG.musicUrl` o `CONFIG.musicTitle` si deseas otra canción.
- Edita el `title`, `note`, `date` o `objectPosition` de cualquier recuerdo en `MEMORIES`.
- Puedes marcar favoritos con el corazón dentro del visor (se guardan en el navegador).
