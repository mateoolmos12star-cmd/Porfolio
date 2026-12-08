# Portafolio profesional — Harrison Mateo Olmos Forero

Portafolio bilingüe en español e inglés para presentar experiencia, habilidades, proyectos y hojas de vida imprimibles.

## Sitio publicado

[Abrir el portafolio en GitHub Pages](https://mateoolmos12star-cmd.github.io/Porfolio/)

## Estructura

```text
.
├── index.html
├── assets/
│   ├── docs/Harrison_Olmos_CV_OnePage.pdf
│   ├── cv_code/main.typ
│   └── foto_perfil.png
└── src/
    ├── index.html
    ├── cv-es.html
    ├── cv-en.html
    ├── js/index.js
    └── styles/
        ├── index.css
        └── cv.css
```

## Ejecutar localmente

Desde la carpeta raíz del repositorio, inicia un servidor estático:

```sh
python3 -m http.server 8000
```

Abre <http://localhost:8000/>. La página raíz dirige al portafolio dentro de `src/`, conservando las rutas de assets relativas.

## Hojas de vida

Abre la sección de contacto o visita `src/cv-es.html` / `src/cv-en.html`. El botón **Guardar como PDF / Save as PDF** abre el diálogo de impresión del navegador; selecciona **Guardar como PDF** y tamaño de papel **A4**.

## Publicar en GitHub Pages

En **Settings → Pages**, selecciona la rama publicada y la carpeta raíz (`/(root)`). El archivo `index.html` de la raíz redirige a `src/index.html`. No se requiere proceso de compilación ni dependencias.
