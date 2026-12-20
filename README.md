# Juan Guillermo Rueda Castrillón | Portafolio

Web estática para GitHub Pages. No necesita instalar dependencias ni compilar.

## Cómo actualizarla

En GitHub, abre el archivo que quieras cambiar, pulsa el lápiz (Edit) y guarda el cambio en `main`. Si Pages está configurado para publicar desde `main` y la raíz, GitHub actualizará el sitio con el nuevo commit.

| Contenido | Dónde editarlo |
| --- | --- |
| Presentación y retrato | `index.html` y `portrait.webp` |
| Experiencia, formación y competencias | `cv/index.html` |
| CV descargable | Sustituye `guillermo-rueda-cv.pdf` por la versión para compartir. No incluyas tu teléfono ni datos que quieras mantener privados. |
| Proyectos, publicaciones y charlas | `research/index.html` |
| Artículos y sus capturas | `policy-writing/index.html` y `articles/` |
| Portfolio de escritos en PDF | `guillermo-rueda-policy-writing.pdf` |
| Docencia y contacto | `teaching/index.html` y `contact/index.html` |

Para un proyecto, duplica una entrada del bloque de investigación y cambia el título, el resumen y los enlaces. Para un vídeo, añade una entrada con título, evento, fecha y un enlace al vídeo público en YouTube o Vimeo; no necesitas subir el vídeo al repositorio.

Ejemplo para pegar en la sección de charlas de `research/index.html`:

```html
<li><a href="URL_DEL_VIDEO">Título de la charla</a>, nombre del evento, mes y año.</li>
```

Conserva los enlaces relativos para que el sitio funcione también si cambia el nombre del repositorio.
