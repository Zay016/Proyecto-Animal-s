# Animal's · Veterinaria y pet shop

Sitio web para una veterinaria con pet shop, hecho con **HTML y SCSS** (sin frameworks ni JavaScript).
Proyecto de la cursada de desarrollo web.

## Páginas

| Página | Qué tiene |
|---|---|
| `index.html` | Portada, quiénes somos, novedades |
| `pages/especialidades.html` | Internación, cirugía y lista de especialistas |
| `pages/productos.html` | Productos separados por línea (antiparasitaria, senior, antibiótica, dermo) |
| `pages/clientes.html` | Pacientes de la clínica y la obra social BIENAN |
| `pages/contacto.html` | Formulario de registro y mapa |

## Cómo verlo

Abrir `index.html` en el navegador, o usar la extensión **Live Server** de VS Code.

## Estilos

Los estilos se escriben en `scss/` y se compilan a `css/styles.css`:

```
scss/
├── main.scss            importa todo
├── _base.scss           variables (colores, fuentes, medidas), botones y clases comunes
├── components/
│   ├── _header.scss     menú (en celular es hamburguesa con un checkbox, sin js)
│   └── _footer.scss
└── pages/               un archivo por página
```

Para compilar se puede usar la extensión **Live Sass Compiler** o desde la terminal:

```bash
npx sass --watch scss/main.scss css/styles.css
```

## Cosas que fui mejorando

- Saqué las imágenes que no se usaban y comprimí las demás (la carpeta `img` pasó de 34 MB a 5 MB).
- Arreglé rutas rotas (el logo del index no cargaba) y nombres de archivos con espacios.
- El header tenía una regla para todas las `img` que deformaba las fotos.
- Diseño nuevo: portada con botones, tarjetas, grillas responsive y el mismo footer en todas las páginas.
- Formulario con `id` únicos y etiquetas bien asociadas.

## Hecho con

HTML5 · SCSS · Google Fonts (Nunito y Noto Sans)
