# ✈ TravelBloom – Travel Recommendation

Página web de recomendaciones de viaje hecha con **HTML, CSS y JavaScript puro** (sin frameworks ni librerías).

Es un proyecto de práctica: lo hice para demostrar el uso de las tres herramientas básicas del desarrollo web para armar una página completa, con estructura, estilos y funcionalidad.

![Búsqueda de países](screenshots/busqueda-country.png)

## ¿Qué hace?

- **Barra de navegación** con enlaces a las secciones *Home*, *About Us* y *Contact Us*.
- **Buscador de destinos**: escribes una palabra clave y aparecen tarjetas con imagen y descripción.
  - `beach` / `beaches` → playas
  - `temple` / `temples` → templos
  - `country` / `countries` → todas las ciudades
  - El nombre de un país (`japan`, `australia`, `brazil`) → las ciudades de ese país
- **Botón Clear** para limpiar los resultados.
- **Sección About Us** con la descripción de la empresa y tarjetas del equipo.
- **Formulario de contacto** con validación básica de HTML (campos obligatorios y formato de email).

## Lo que demuestra cada herramienta

| Herramienta | Qué se usó |
|---|---|
| **HTML** | Estructura semántica (`nav`, `main`, `section`, `aside`, `article`, `form`), formularios con `label` y atributos `required`, enlaces internos con anclas. |
| **CSS** | Layout con Flexbox y CSS Grid, imagen de fondo con degradado superpuesto, tarjetas con sombras y bordes redondeados, estilos de botones y formulario. |
| **JavaScript** | Manipulación del DOM, eventos (`addEventListener`), `fetch()` para leer un archivo JSON, recorrido de datos con `forEach` y creación dinámica de HTML con template literals. |

## Estructura del proyecto

```
travelRecommendation/
├── index.html                          # Página principal
├── css/
│   └── travel_recommendation.css       # Estilos
├── js/
│   └── travel_recommendation.js        # Lógica del buscador
├── data/
│   └── travel_recommendation_api.json  # Datos de los destinos
├── images/                             # Fotos de los destinos y fondo
└── screenshots/                        # Capturas del proyecto funcionando
```

## Cómo ejecutarlo

El buscador usa `fetch()` para leer el JSON, así que la página tiene que abrirse desde un servidor local (si abres `index.html` con doble clic, el navegador bloquea la lectura del archivo).

Opción 1 – VS Code: instala la extensión **Live Server**, haz clic derecho en `index.html` y elige *Open with Live Server*.

Opción 2 – Python:

```bash
git clone https://github.com/ferdoingy/travelRecommendation.git
cd travelRecommendation
python -m http.server 8000
```

Luego abre `http://localhost:8000` en el navegador.

## Capturas

| Búsqueda: `temple` | Búsqueda: `beach` |
|---|---|
| ![Templos](screenshots/busqueda-temple.png) | ![Playas](screenshots/busqueda-beach.png) |

## Autor

**Fernando Rondon** – [@ferdoingy](https://github.com/ferdoingy)
