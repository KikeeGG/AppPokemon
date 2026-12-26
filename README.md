# Ultraball, mi Pokédex pensada para ver datos de manera rapidísima.

[![Ver demo](https://img.shields.io/badge/Ver_demo-Pulsa_aqu%C3%AD-ffcc33?style=for-the-badge&labelColor=233044)](https://kikeegg.github.io/AppPokemon/)

Web app (HTML + JavaScript puro) pensada para iPhone: se abre desde Safari y se añade a la pantalla de inicio como si fuera una app.
Busca un Pokémon (por nombre en español o inglés, o por número) y ve sus stats, habilidades, evoluciones y debilidades.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html`, `style.css`, `app.js` | La app |
| `datos.json` | Nombres en español, lista de Pokémon/habilidades, tabla de tipos. Se carga una vez y queda en caché |
| `service-worker.js` | Caché y modo sin conexión |
| `manifest.json`, `icon-*.png` | Icono y datos de la app instalada |
| `assets/backgrounds/<tipo>.gif` | Fondos animados por tipo (opcional; ver abajo) |
| `herramientas/generar-datos.py` | Regenera `datos.json` cuando salgan Pokémon nuevos |
