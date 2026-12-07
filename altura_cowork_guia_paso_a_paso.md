# Altura Cowork — Guía de estudio y reconstrucción

Esta guía acompaña a `altura_cowork_codigo_comentado.html`. El proyecto es una landing page de una sola página hecha con HTML semántico y Tailwind CSS v3 por CDN, sin JavaScript propio.

> Importante: el simulacro original pide que practiques sin IA durante la prueba. Usa esta guía para estudiar antes y comparar después, no durante el ejercicio evaluado.

## 1. Qué estás construyendo

Una landing page de Altura Cowork con estas partes:

1. Header: logo y navegación.
2. Hero: título principal, descripción y formulario de visita.
3. Nosotros: texto e imagen.
4. Espacios: lista de los servicios.
5. FAQ y boletín: preguntas desplegables y formulario.
6. Opiniones: tres testimonios con desplazamiento horizontal en móvil.
7. Precios: tres planes.
8. Footer: derechos y enlaces.

El objetivo no es memorizar 300 líneas. Es reconocer patrones y repetirlos.

---

## 2. Estructura inicial: lo primero que debes escribir

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Altura Cowork</title>
  <meta name="description" content="Espacios de coworking en Medellín.">
</head>
<body>
  <header></header>
  <main></main>
  <footer></footer>
</body>
</html>
```

### Qué significa cada parte

- `<!DOCTYPE html>`: activa el modo estándar de HTML5.
- `<html lang="es">`: indica que el idioma del documento es español.
- `<head>`: contiene configuración, enlaces a fuentes y hojas de estilo.
- `charset="UTF-8"`: permite caracteres como ñ y tildes.
- `viewport`: hace que el ancho de la página coincida con el ancho del dispositivo; es esencial para responsive.
- `<title>`: título de la pestaña.
- `description`: resumen usado por buscadores.
- `<body>`: contenido visible.
- `<header>`: cabecera de la página.
- `<main>`: contenido principal. Normalmente hay uno por página.
- `<footer>`: pie de página.

**Orden mental:** documento → configuración → cabecera → contenido → pie.

---

## 3. Cargar Tailwind y configurar el tema

En el `<head>` se carga Tailwind:

```html
<script src="https://cdn.tailwindcss.com"></script>
```

Ese script permite usar clases como `flex`, `p-4`, `text-center`, `md:grid-cols-2`, etc.

### Configuración de colores y tipografía

```html
<script>
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          fondo: "#0F1720",
          tarjeta: "#1A2535",
          acento: "#FFB347",
          texto: "#FFFFFF",
          secundario: "#94A3B8"
        },
        fontFamily: {
          sans: ["Poppins", "sans-serif"]
        },
        borderRadius: {
          tarjeta: "20px",
          boton: "999px"
        }
      }
    }
  }
</script>
```

- `tailwind.config`: objeto donde se personaliza Tailwind.
- `theme`: zona de configuración visual.
- `extend`: añade valores nuevos sin borrar la paleta y escalas predeterminadas.
- `colors`: crea colores propios. Por ejemplo `fondo` genera `bg-fondo`, `text-fondo` y `border-fondo`.
- `fontFamily`: crea familias tipográficas. `font-sans` usará Poppins.
- `borderRadius`: crea radios. `rounded-tarjeta` y `rounded-boton`.

Los nombres después de `colors` son nombres que tú eliges. Lo importante es mantenerlos consistentes.

### Google Fonts

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
```

- `preconnect`: prepara la conexión para acelerar la descarga.
- `href`: dirección de la fuente.
- `wght`: pesos de fuente que se solicitan.
- `display=swap`: muestra una fuente alternativa mientras carga Poppins.

---

## 4. CSS propio: qué hace y cuándo usarlo

El proyecto usa CSS adicional solo para dos cosas: foco de teclado y feedback visual del correo.

```css
:focus-visible {
  outline: 2px solid #FFB347;
  outline-offset: 3px;
}

input:invalid:not(:placeholder-shown) {
  border-color: #FF6B6B;
}
```

### Selectores y propiedades

- `:focus-visible`: selecciona un elemento cuando tiene foco visible, especialmente al navegar con teclado.
- `outline`: dibuja un contorno sin ocupar espacio del layout.
- `outline: 2px solid ...`: grosor, tipo de línea y color.
- `outline-offset`: separa el contorno del elemento.
- `input`: selecciona los campos input.
- `:invalid`: se activa cuando el valor no cumple la validación.
- `:not(...)`: niega una condición.
- `:placeholder-shown`: se cumple mientras se muestra el placeholder, normalmente cuando el campo está vacío.
- `border-color`: cambia el color del borde.

La combinación `:invalid:not(:placeholder-shown)` evita mostrar el error rojo antes de que la persona escriba algo.

### Validación nativa del correo

```html
<input type="email" required placeholder="nombre@correo.com">
```

- `type="email"`: el navegador comprueba el formato básico del correo.
- `required`: el campo no puede quedar vacío.
- `placeholder`: muestra una pista dentro del campo.
- No hay JavaScript propio: la validación básica la hace el navegador.

---

## 5. HTML semántico: qué etiqueta elegir

| Etiqueta | Para qué sirve |
|---|---|
| `header` | Cabecera de página o sección |
| `nav` | Grupo de enlaces de navegación |
| `main` | Contenido principal |
| `section` | Agrupa contenido de un mismo tema |
| `article` | Contenido independiente, como una tarjeta/testimonio |
| `footer` | Pie de página o sección |
| `h1` | Título principal; normalmente uno por página |
| `h2` | Título de una sección |
| `h3` | Subtítulo dentro de una sección o tarjeta |
| `p` | Párrafo |
| `ul` | Lista no ordenada |
| `li` | Elemento de una lista |
| `a` | Navegación a otra dirección o ancla |
| `button` | Ejecuta una acción, como enviar un formulario |
| `form` | Agrupa controles para enviar información |
| `label` | Nombre accesible de un campo |
| `input` | Campo de entrada |
| `img` | Imagen |
| `details` | Contenedor desplegable nativo |
| `summary` | Título clicable de `details` |
| `figure` | Contenido ilustrativo/cita agrupada |
| `figcaption` | Descripción o autor del contenido de `figure` |
| `blockquote` | Cita extensa |
| `span` | Contenedor en línea sin significado propio |

### Atributos de accesibilidad

- `id`: identificador único; también permite enlazar a una sección.
- `href="#about"`: lleva al elemento cuyo `id` es `about`.
- `aria-label`: da un nombre accesible cuando el texto visible no basta para distinguir una navegación.
- `aria-labelledby="about-title"`: toma el nombre accesible del elemento que tiene ese id.
- `aria-hidden="true"`: oculta un elemento decorativo a lectores de pantalla.
- `alt`: texto alternativo de una imagen.
- `width` y `height`: reservan proporción y espacio para reducir saltos de layout.
- `loading="lazy"`: aplaza la descarga de imágenes que están fuera de la zona inicial.
- `for` en `label`: conecta la etiqueta con el `id` del input.
- `name`: nombre del dato al enviar el formulario.
- `autocomplete="email"`: indica al navegador que puede sugerir un correo guardado.

---

## 6. Diccionario de Tailwind que aparece en el proyecto

### Colores

| Clase | Qué hace |
|---|---|
| `bg-fondo` | Fondo con el color personalizado `fondo` |
| `bg-tarjeta` | Fondo de tarjetas |
| `bg-acento` | Fondo ámbar |
| `bg-pie` | Fondo del footer |
| `text-texto` | Texto blanco |
| `text-secundario` | Texto gris azulado |
| `text-acento` | Texto ámbar |
| `text-fondo` | Texto del color oscuro |
| `border-white/20` | Borde blanco con 20% de opacidad |

### Espaciado

Tailwind usa una escala. En general, cada unidad equivale a 0.25rem (4px) con el tamaño base habitual del navegador.

| Clase | Significado |
|---|---|
| `p-4` | Padding en los cuatro lados |
| `px-4` | Padding izquierda y derecha |
| `py-16` | Padding arriba y abajo |
| `mt-4` | Margen superior |
| `mx-auto` | Márgenes laterales automáticos; centra un bloque con ancho definido |
| `gap-4` | Separación entre elementos hijos de flex o grid |

### Ancho y alto

| Clase | Significado |
|---|---|
| `w-full` | 100% del ancho disponible |
| `max-w-6xl` | Limita el ancho máximo |
| `max-w-xl` | Ancho máximo menor |
| `min-h-11` | Altura mínima de 44px en la escala Tailwind usada |
| `flex-1` | El elemento puede crecer para ocupar el espacio disponible |

### Texto

| Clase | Significado |
|---|---|
| `text-sm` | Texto pequeño |
| `text-xl` | Texto grande |
| `text-3xl` | Texto de título |
| `font-semibold` | Peso 600 |
| `font-bold` | Peso 700 |
| `text-center` | Centra el texto |
| `leading-tight` | Reduce el interlineado |

### Bordes y formas

| Clase | Significado |
|---|---|
| `border` | Añade borde |
| `rounded-tarjeta` | Radio personalizado de 20px |
| `rounded-boton` | Radio tipo píldora |
| `rounded-full` | Círculo/píldora muy redondeada |

### Layout

| Clase | Significado |
|---|---|
| `block` | Elemento de bloque |
| `hidden` | Oculta el elemento (`display:none`) |
| `flex` | Activa Flexbox |
| `flex-col` | Flex en columna |
| `flex-row` | Flex en fila |
| `items-center` | Alinea elementos en el eje cruzado |
| `justify-between` | Distribuye elementos dejando espacio entre ellos |
| `justify-center` | Centra en el eje principal |
| `grid` | Activa CSS Grid |
| `grid-cols-2` | Dos columnas |
| `grid-cols-3` | Tres columnas |
| `place-items-center` | Centra en ambos ejes |
| `overflow-x-auto` | Permite desplazamiento horizontal si hace falta |

### Estados y variantes

| Clase | Significado |
|---|---|
| `hover:text-acento` | Cambia el texto al pasar el puntero |
| `focus-visible:outline-acento` | Estilo de foco de teclado |
| `active:scale-95` | Reduce un poco el elemento mientras se presiona |
| `transition` | Anima cambios compatibles |
| `md:hidden` | Oculta desde el breakpoint md |
| `md:flex` | Activa flex desde md |
| `md:grid-cols-2` | Dos columnas desde md |
| `sm:flex-row` | Fila desde sm |
| `group-open:rotate-45` | Rota el hijo cuando el details padre está abierto |

---

## 7. Responsive: cómo pensar mobile-first

Mobile-first significa que primero haces la versión móvil sin prefijo. Luego agregas cambios para pantallas mayores.

Breakpoints habituales de Tailwind v3:

- `sm:` desde 640px.
- `md:` desde 768px.
- `lg:` desde 1024px.

Ejemplo:

```html
<div class="flex flex-col gap-3 sm:flex-row">
```

- En móvil: `flex-col`, los hijos van uno debajo del otro.
- Desde 640px: `sm:flex-row`, pasan a estar en fila.
- `gap-3`: separación entre los hijos en ambos tamaños.

Ejemplo de Grid:

```html
<div class="grid gap-8 md:grid-cols-2">
```

- Móvil: grid de una columna (porque no se define otra cantidad).
- Desde 768px: dos columnas.
- `gap-8`: espacio entre filas y columnas.

**Regla para recordar:** una dimensión (fila/columna) → Flexbox. Dos dimensiones (filas y columnas) → Grid.

---

## 8. Cómo funcionan las interacciones sin JavaScript

### A. Menú móvil con details/summary

```html
<details>
  <summary>Menú</summary>
  <nav>...</nav>
</details>
```

- `details` es el contenedor desplegable.
- `summary` es el control que abre/cierra.
- El navegador gestiona el estado.
- `md:hidden` puede ocultar este menú en escritorio.
- No se necesita JavaScript.

En la versión comentada se usa un menú desplegable sencillo para facilitar el aprendizaje. Si el enunciado exige exactamente el patrón checkbox + `peer`, usa el patrón del README original.

### B. FAQ

```html
<details>
  <summary>¿Pregunta?</summary>
  <p>Respuesta.</p>
</details>
```

Es el mismo mecanismo nativo. Puedes abrir/cerrar con clic o teclado.

### C. Carrusel de testimonios

El proyecto no programa un carrusel con JavaScript. Utiliza el scroll horizontal del navegador:

- `flex`: coloca las tarjetas en fila.
- `overflow-x-auto`: permite desplazarse horizontalmente.
- `snap-x`: activa ajuste de desplazamiento en el eje horizontal.
- `snap-center`: cada tarjeta intenta quedar centrada.
- `min-w-[85%]`: cada tarjeta ocupa al menos el 85% del contenedor, dejando ver que hay más.
- `md:grid md:grid-cols-3`: en escritorio se muestran tres columnas.
- Los indicadores son enlaces a `id` de cada tarjeta.

### D. Hero decorativo con gradientes

- `radial-gradient(...)`: crea un resplandor circular.
- `repeating-linear-gradient(...)`: repite líneas diagonales.
- Son fondos CSS, no imágenes.
- Si se usan capas `absolute`, la sección debe tener `relative` para servir de referencia.
- `inset-0` hace que una capa cubra todos los lados del contenedor.

---

## 9. Paso a paso para recrear el proyecto desde cero

Hazlo en este orden. No empieces decorando; primero asegúrate de que toda la estructura exista.

### Paso 1 — Crear la carpeta

```text
altura-cowork/
├── index.html
└── README.md
```

Abre `index.html` en VS Code y escribe la estructura HTML5.

### Paso 2 — Completar el head

Añade:
1. `charset`.
2. `viewport`.
3. `title` y `description`.
4. Google Fonts.
5. CDN de Tailwind.
6. `tailwind.config` con colores y tipografía.
7. CSS propio mínimo.

Prueba que Tailwind funciona poniendo temporalmente `class="text-red-500"` en un párrafo.

### Paso 3 — Crear el esqueleto semántico

Antes de estilos, escribe:

```html
<body>
  <header></header>
  <main>
    <section id="hero"></section>
    <section id="about"></section>
    <section id="spaces"></section>
    <section id="faq"></section>
    <section id="testimonials"></section>
    <section id="pricing"></section>
  </main>
  <footer></footer>
</body>
```

Agrega un `h1` para el hero y `h2` para cada sección. Revisa que los ids coincidan con los enlaces del menú.

### Paso 4 — Construir el header

1. Escribe el logo como enlace a `#home`.
2. Crea una lista `ul` con enlaces `li > a`.
3. Añade el menú móvil nativo con `details/summary` o usa checkbox + label + `peer` si eso es lo que practicaste.
4. Aplica `flex`, `items-center`, `justify-between`.
5. Usa `hidden` y `md:block` para separar móvil/escritorio.

### Paso 5 — Construir el hero

1. Añade `h1`, párrafo y formulario.
2. En el formulario agrega `label`, `input type="email"` y `button`.
3. Apila el formulario en móvil con `flex-col`.
4. Cambia a fila desde `sm:` con `sm:flex-row`.
5. Agrega el fondo decorativo CSS al final, cuando el contenido ya esté bien.

### Paso 6 — Hacer Nosotros y Espacios

Para cada sección:
1. `section` con `id` y `aria-labelledby`.
2. Contenedor con `mx-auto`, `max-w-6xl` y padding horizontal.
3. `grid gap-... md:grid-cols-2`.
4. En Nosotros, texto e imagen.
5. En Espacios, una lista `ul` con tres `li`.

### Paso 7 — Crear FAQ y boletín

1. Haz tres bloques `details`.
2. Dentro de cada uno pon `summary` y un párrafo de respuesta.
3. Al lado crea el formulario de suscripción.
4. Reutiliza las mismas clases del formulario hero.

### Paso 8 — Crear testimonios

1. Crea tres `article`.
2. Cada tarjeta debe tener autor y cita.
3. En móvil usa `flex`, `overflow-x-auto`, `snap-x` y `snap-center`.
4. Añade tres enlaces indicadores apuntando a los ids.
5. En escritorio cambia a `md:grid md:grid-cols-3`.

### Paso 9 — Crear precios

1. Contenedor `grid`.
2. Tres `article`.
3. En móvil una columna.
4. En escritorio `md:grid-cols-3`.
5. Destaca visualmente el plan recomendado, pero mantén contraste.

### Paso 10 — Footer y revisión

1. Añade copyright y enlaces.
2. Comprueba que cada `href="#..."` apunta a un `id` existente.
3. Prueba ancho 320px, 768px y 1280px.
4. Navega con Tab y revisa el foco visible.
5. Prueba un correo inválido y uno válido.
6. Ejecuta el validador HTML.

---

## 10. Plan de tiempo para el simulacro (2 horas y 30 minutos)

| Tiempo | Trabajo |
|---|---|
| 0–10 min | Leer el enunciado, crear archivos, cargar Tailwind y tokens |
| 10–45 min | HTML semántico de todas las secciones |
| 45–100 min | Estilos y layout de cada sección |
| 100–130 min | Responsive, menú y carrusel |
| 130–140 min | Precios (plus) |
| 140–150 min | Validación, teclado y prueba en móvil |

Si un detalle visual consume demasiado tiempo, déjalo sencillo y continúa. El simulacro pondera HTML semántico, estilos, responsive y calidad del código; no sacrifiques una sección completa por un icono.

---

## 11. Preguntas que debes poder responder

1. ¿Cuál es la diferencia entre `header`, `main`, `section` y `footer`?
2. ¿Por qué se usa `label` asociado a un `input`?
3. ¿Qué diferencia hay entre `a` y `button`?
4. ¿Qué hace `required`?
5. ¿Qué diferencia hay entre Flexbox y Grid?
6. ¿Qué significa mobile-first?
7. ¿Qué hace el prefijo `md:`?
8. ¿Cómo funciona `details/summary` sin JavaScript?
9. ¿Cómo se hace el scroll horizontal de testimonios?
10. ¿Para qué sirve `alt` en una imagen?
11. ¿Por qué se usa `aria-label` en una navegación?
12. ¿Qué diferencia hay entre `hover` y `focus-visible`?

Si puedes responderlas y reconstruir una sección sin mirar, estás aprendiendo el patrón y no memorizando el archivo.
