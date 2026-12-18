# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static personal portfolio site (Spanish-language content). Plain HTML + CSS, no build system, package manager, tests, or linter. To "run" it, open `index.html` in a browser (or serve the folder with any static server).

## Structure

- `index.html` — single page: hero centrado (foto, botones "Ver proyectos"/"Contacto", iconos GitHub/LinkedIn) y un grid bento (`.bento`, 6 columnas) con `#Sobremi`, `#Proyectos` y `#Contacto`. Proyectos: dos tarjetas principales (`.tile-featured` LITEC, `.tile-second` FiberRural) y dos compactas (`.tile-compact`). El botón "Copiar correo" usa un `<script>` inline al final del archivo.
- `css/styles.css` — todo el estilo. Tema oscuro con variables en `:root` (`--bg`, `--accent` cian, `--accent-2` índigo, etc.); fuentes Inter y JetBrains Mono desde Google Fonts. Breakpoints en 900px (tableta) y 600px (una sola columna).
- `assets/images/` (profile photo, logo) and `assets/icons/` (favicon).
- `js/main.js` — currently empty and not referenced by `index.html`.

## Gotchas

- Git also tracks an empty `JS/main.js` (uppercase) alongside the on-disk `js/main.js`; on Windows these collide by case. Use lowercase `js/` for any new script and be careful when renaming/removing to avoid case-only git issues.
- Al editar con Python en Git Bash, abre/escribe los archivos con `encoding='utf-8'` (el contenido tiene tildes). No uses `cmd.exe /c start` para abrir el navegador (queda colgado); usa `Start-Process` desde PowerShell.
- Commit messages in this repo are short and in Spanish (e.g. "Agregando logo", "Mejorando diseno").
