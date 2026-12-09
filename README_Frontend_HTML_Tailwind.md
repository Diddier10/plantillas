# Guía intensiva de Frontend: HTML Semántico y Tailwind CSS por CDN

> **Objetivo:** aprender y practicar los fundamentos de HTML5 semántico,
> Tailwind CSS mediante CDN y diseño Mobile-First/Responsive.\
> **Duración de estudio sugerida:** 2 horas.\
> **Enfoque:** teoría breve, ejemplos prácticos y patrones frecuentes en
> pruebas técnicas.

------------------------------------------------------------------------

## Índice

1.  [Plan de estudio](#plan-de-estudio)
2.  [Módulo 1: HTML semántico](#módulo-1-html-semántico---25-minutos)
    -   [Qué es HTML](#11-qué-es-html)
    -   [Estructura base HTML5](#12-estructura-base-html5)
    -   [Qué es HTML semántico](#13-qué-es-html-semántico)
    -   [Las siete etiquetas
        principales](#14-las-siete-etiquetas-principales)
    -   [Diferencia entre section y
        article](#15-diferencia-entre-section-y-article)
    -   [Ejemplo completo](#16-ejemplo-práctico-tienda-online)
3.  [Módulo 2: Tailwind CSS por
    CDN](#módulo-2-tailwind-css-por-cdn---45-minutos)
    -   [Qué es Tailwind](#21-qué-es-tailwind-css)
    -   [Conexión CDN](#22-conectar-tailwind-mediante-cdn)
    -   [Sistema de clases](#23-sistema-de-clases-de-utilidad)
    -   [Espaciado](#24-espaciado-padding-margin-y-space)
    -   [Tipografía y colores](#25-tipografía-y-colores)
    -   [Layout: Flexbox y
        Grid](#26-layout-y-alineación-flex-grid-justify-items-y-gap)
    -   [Dimensiones, bordes y
        sombras](#27-dimensiones-bordes-y-sombras)
    -   [Tarjeta de producto](#28-ejemplo-práctico-tarjeta-de-producto)
4.  [Módulo 3: Mobile-First y
    Responsive](#módulo-3-mobile-first-y-diseño-responsive---30-minutos)
    -   [Responsive Design](#31-qué-es-responsive-design)
    -   [Mobile-First](#32-qué-significa-mobile-first)
    -   [Breakpoints](#33-breakpoints-de-tailwind)
    -   [Patrones responsive](#34-patrones-responsive-fundamentales)
    -   [Tienda responsive
        completa](#35-proyecto-práctico-tienda-responsive)
    -   [Errores comunes](#36-errores-comunes-en-responsive)
5.  [Módulo 4: Buenas
    prácticas](#módulo-4-consejos-de-oro-para-el-frontend---20-minutos)
6.  [Chuleta de repaso](#chuleta-de-repaso)
7.  [Evaluaciones de práctica](#evaluaciones-de-práctica)
8.  [Checklist antes del examen](#checklist-antes-del-examen)

------------------------------------------------------------------------

# Plan de estudio

  Módulo      Contenido                                      Tiempo
  ----------- ----------------------------------- -----------------
  1           HTML semántico                             25 minutos
  2           Tailwind CSS por CDN y utilidades          45 minutos
  3           Mobile-First y Responsive                  30 minutos
  4           Buenas prácticas frontend                  20 minutos
  **Total**                                         **120 minutos**

------------------------------------------------------------------------

# Módulo 1: HTML semántico - 25 minutos

## 1.1 Qué es HTML

HTML significa **HyperText Markup Language** (lenguaje de marcado de
hipertexto). Se utiliza para definir la estructura y el significado del
contenido de una página web.

Una forma sencilla de entenderlo es pensar en una casa:

-   HTML representa la estructura: habitaciones, puertas y espacios.
-   Las etiquetas identifican qué función cumple cada parte.
-   El navegador interpreta el documento y presenta su contenido.

Ejemplo:

``` html
<h1>Mi primera página web</h1>
<p>Estoy aprendiendo desarrollo frontend.</p>
<button>Conocer más</button>
```

-   `<h1>` representa el título principal.
-   `<p>` representa un párrafo.
-   `<button>` representa un botón.

**Idea clave:** HTML define principalmente la estructura y el
significado; no es el encargado de construir por sí solo todo el diseño
visual.

## 1.2 Estructura base HTML5

Todo documento HTML debe partir de una estructura ordenada:

``` html
<!DOCTYPE html>
<html lang="es">

<head>
    <!-- Codificación para admitir tildes y caracteres especiales -->
    <meta charset="UTF-8">

    <!-- Hace que el ancho de la página siga el ancho del dispositivo -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <!-- Texto que aparece en la pestaña del navegador -->
    <title>Mi primera página</title>
</head>

<body>
    <!-- Aquí se escribe el contenido visible de la página -->
    <h1>Bienvenido</h1>
    <p>Estoy aprendiendo HTML semántico.</p>
</body>

</html>
```

  -----------------------------------------------------------------------
  Elemento                            Función
  ----------------------------------- -----------------------------------
  `<!DOCTYPE html>`                   Indica al navegador que el
                                      documento utiliza HTML5.

  `<html lang="es">`                  Contiene todo el documento e
                                      identifica el idioma principal.

  `<head>`                            Incluye metadatos y configuración
                                      que no forman el contenido
                                      principal visible.

  `<meta charset="UTF-8">`            Permite representar correctamente
                                      tildes, eñes y otros caracteres.

  `<meta name="viewport"...>`         Configura el viewport para que el
                                      diseño pueda adaptarse a la
                                      pantalla.

  `<title>`                           Define el título de la pestaña del
                                      navegador.

  `<body>`                            Contiene el contenido de la página
                                      que se presenta al usuario.
  -----------------------------------------------------------------------

La etiqueta `viewport` es fundamental para el diseño responsive. Una
configuración habitual es:

``` html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

-   `width=device-width`: el ancho del viewport sigue el ancho del
    dispositivo.
-   `initial-scale=1.0`: establece la escala inicial de visualización.

## 1.3 Qué es HTML semántico

HTML semántico consiste en utilizar etiquetas cuyo nombre comunica el
significado o propósito del contenido.

Por ejemplo, una página podría construirse usando únicamente elementos
genéricos:

``` html
<div>
    <div>Mi tienda</div>
    <div>Inicio | Productos | Contacto</div>
    <div>Catálogo de ropa</div>
    <div>Información adicional</div>
    <div>Todos los derechos reservados</div>
</div>
```

El navegador puede mostrar el contenido, pero la estructura no comunica
claramente qué parte es el encabezado, la navegación o el contenido
principal.

Una estructura semántica expresa mejor esa organización:

``` html
<header>
    <h1>Mi tienda</h1>
</header>

<nav>
    <a href="#inicio">Inicio</a>
    <a href="#productos">Productos</a>
    <a href="#contacto">Contacto</a>
</nav>

<main>
    <section>
        <h2>Catálogo de ropa</h2>
    </section>

    <aside>
        <h2>Información adicional</h2>
    </aside>
</main>

<footer>
    Todos los derechos reservados.
</footer>
```

### ¿Por qué importa?

1.  **Accesibilidad:** las tecnologías de asistencia, como los lectores
    de pantalla, pueden reconocer mejor las regiones y facilitar la
    navegación.
2.  **SEO:** los motores de búsqueda pueden interpretar mejor la
    organización y el contexto del contenido. El uso semántico ayuda a
    describir la página, aunque no garantiza por sí solo una mejor
    posición.
3.  **Mantenimiento:** otros desarrolladores pueden comprender más
    fácilmente la estructura.
4.  **Claridad:** el código expresa la intención del contenido, no
    solamente su apariencia.

No significa que `<div>` esté prohibido. Es un contenedor genérico útil
cuando no existe una etiqueta semántica más apropiada.

## 1.4 Las siete etiquetas principales

### `<header>` - Encabezado

Representa la cabecera de una página o de una sección. Puede contener el
logotipo, el nombre del sitio, una introducción o elementos de cabecera.

``` html
<header>
    <h1>Mi tienda</h1>
    <p>Moda para todos</p>
</header>
```

### `<nav>` - Navegación

Agrupa los enlaces principales que permiten desplazarse por el sitio o
por sus secciones.

``` html
<nav>
    <a href="#inicio">Inicio</a>
    <a href="#productos">Productos</a>
    <a href="#contacto">Contacto</a>
</nav>
```

No todos los enlaces de una página tienen que estar dentro de `<nav>`;
se utiliza para bloques importantes de navegación.

### `<main>` - Contenido principal

Contiene el contenido central y único de la página. Normalmente se
utiliza un solo `<main>` visible por documento.

``` html
<main>
    <h1>Nuestros productos</h1>
    <p>Conoce nuestro catálogo.</p>
</main>
```

### `<section>` - Sección temática

Agrupa contenido relacionado por un mismo tema. Habitualmente incluye un
encabezado.

``` html
<section>
    <h2>Nuestros servicios</h2>
    <p>Ofrecemos diseño y desarrollo web.</p>
</section>
```

### `<article>` - Contenido independiente

Representa una unidad de contenido que puede tener sentido por sí misma,
como una noticia, una publicación, una reseña o una tarjeta de producto
con contenido propio.

``` html
<article>
    <h2>Camiseta deportiva</h2>
    <p>Precio: $80.000</p>
</article>
```

### `<aside>` - Contenido complementario

Contiene información relacionada indirectamente con el contenido
principal: recomendaciones, filtros, enlaces relacionados o información
complementaria.

``` html
<aside>
    <h2>Productos relacionados</h2>
    <p>Descubre otros productos de la tienda.</p>
</aside>
```

### `<footer>` - Pie de página

Representa el pie de una página o de una sección. Puede contener
derechos de autor, datos de contacto o enlaces legales.

``` html
<footer>
    <p>© 2026 Mi tienda</p>
    <p>Contacto: info@mitienda.com</p>
</footer>
```

## 1.5 Diferencia entre `section` y `article`

Es una diferencia habitual en pruebas técnicas:

-   `section`: agrupa contenido que pertenece a un mismo tema.
-   `article`: representa una unidad independiente que podría
    reutilizarse o distribuirse por separado.

Ejemplo: una sección de noticias puede contener varios artículos.

``` html
<section>
    <h2>Últimas noticias</h2>

    <article>
        <h3>Noticia 1</h3>
        <p>Contenido completo de la primera noticia.</p>
    </article>

    <article>
        <h3>Noticia 2</h3>
        <p>Contenido completo de la segunda noticia.</p>
    </article>

    <article>
        <h3>Noticia 3</h3>
        <p>Contenido completo de la tercera noticia.</p>
    </article>
</section>
```

No son etiquetas intercambiables: una sección agrupa por tema; un
artículo representa contenido independiente.

## 1.6 Ejemplo práctico: tienda online

Este ejemplo reúne las etiquetas semánticas:

``` html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tienda Kora</title>
</head>

<body>

    <!-- Encabezado de la página -->
    <header>
        <h1>Tienda Kora</h1>
        <p>Moda para todos</p>
    </header>

    <!-- Menú de navegación -->
    <nav>
        <a href="#inicio">Inicio</a>
        <a href="#productos">Productos</a>
        <a href="#contacto">Contacto</a>
    </nav>

    <!-- Contenido principal -->
    <main>

        <!-- Sección que agrupa los productos -->
        <section id="productos">
            <h2>Nuestros productos</h2>

            <!-- Cada artículo representa un producto -->
            <article>
                <h3>Camiseta deportiva</h3>
                <p>Precio: $50.000</p>
            </article>

            <article>
                <h3>Pantalón deportivo</h3>
                <p>Precio: $90.000</p>
            </article>
        </section>

        <!-- Información complementaria -->
        <aside>
            <h2>Promociones</h2>
            <p>Obtén descuentos en tu primera compra.</p>
        </aside>

    </main>

    <!-- Pie de página -->
    <footer id="contacto">
        <p>© 2026 Tienda Kora</p>
        <p>Contacto: info@tiendakora.com</p>
    </footer>

</body>
</html>
```

### Qué debes recordar del módulo 1

-   HTML define la estructura y el significado del contenido.
-   HTML semántico permite identificar las regiones y funciones de la
    página.
-   `header`: encabezado.
-   `nav`: navegación.
-   `main`: contenido principal.
-   `section`: agrupación temática.
-   `article`: contenido independiente.
-   `aside`: contenido complementario.
-   `footer`: pie de página.
-   `viewport`: configuración esencial para adaptar la página a
    dispositivos móviles.

------------------------------------------------------------------------

# Módulo 2: Tailwind CSS por CDN - 45 minutos

## 2.1 Qué es Tailwind CSS

Tailwind CSS es un framework de CSS basado en clases de utilidad.
Permite aplicar estilos directamente en los atributos `class` de los
elementos HTML.

Ejemplo:

``` html
<h1 class="text-3xl font-bold text-blue-600">
    Mi primera página
</h1>
```

-   `text-3xl`: establece un tamaño de texto grande.
-   `font-bold`: aplica negrita.
-   `text-blue-600`: aplica color azul al texto.

La idea es combinar clases pequeñas, cada una con una responsabilidad
concreta, para construir el diseño.

## 2.2 Conectar Tailwind mediante CDN

CDN significa *Content Delivery Network* o red de distribución de
contenido. Para practicar con Tailwind CSS 3 se puede utilizar su CDN de
Play.

Dentro de `<head>`, agrega:

``` html
<script src="https://cdn.tailwindcss.com"></script>
```

Documento completo:

``` html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi proyecto Tailwind</title>

    <!-- Carga Tailwind CSS desde el CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
</head>

<body class="bg-gray-100">

    <h1 class="text-3xl font-bold text-blue-600">
        Mi primera página con Tailwind
    </h1>

</body>
</html>
```

### ¿Qué sucede al abrir la página?

1.  El navegador interpreta el documento HTML.
2.  Encuentra el recurso de Tailwind en el CDN.
3.  Descarga y procesa el recurso.
4.  Las clases de utilidad aplican los estilos a los elementos
    correspondientes.

**Nota:** el CDN de Play es útil para aprender, experimentar y crear
prototipos. La documentación oficial de Tailwind no lo recomienda para
proyectos de producción.

## 2.3 Sistema de clases de utilidad

Ejemplo:

``` html
<div class="bg-blue-500 p-4 rounded-lg shadow-md">
    Hola
</div>
```

  Clase           Significado
  --------------- --------------------
  `bg-blue-500`   Fondo azul
  `p-4`           Espaciado interno
  `rounded-lg`    Bordes redondeados
  `shadow-md`     Sombra mediana

Al leer una clase, identifica qué característica visual modifica.

## 2.4 Espaciado: padding, margin y space

### A. Padding (`p-`): espacio interno

Es la distancia entre el contenido y el borde de un elemento.

``` html
<div class="p-4">
    Contenido con espacio interno.
</div>
```

En la escala predeterminada de Tailwind, cada unidad equivale
normalmente a 4 píxeles:

  Clase     Valor
  ------- -------
  `p-1`      4 px
  `p-2`      8 px
  `p-3`     12 px
  `p-4`     16 px
  `p-6`     24 px
  `p-8`     32 px

Direcciones:

  Clase    Función
  -------- -----------------------------------------
  `pt-4`   Padding superior
  `pb-4`   Padding inferior
  `pl-4`   Padding izquierdo
  `pr-4`   Padding derecho
  `px-4`   Padding horizontal: izquierda y derecha
  `py-4`   Padding vertical: arriba y abajo

Ejemplo:

``` html
<div class="px-6 py-4">
    Espaciado horizontal de 24 px y vertical de 16 px.
</div>
```

### B. Margin (`m-`): espacio externo

Es la distancia que separa un elemento de otros elementos.

``` html
<div class="m-4">
    Contenido con margen externo.
</div>
```

  Clase       Función
  ----------- -----------------------------------
  `m-4`       Margen en todas las direcciones
  `mt-4`      Margen superior
  `mb-4`      Margen inferior
  `ml-4`      Margen izquierdo
  `mr-4`      Margen derecho
  `mx-auto`   Márgenes horizontales automáticos
  `mx-4`      Margen izquierdo y derecho
  `my-4`      Margen superior e inferior

Un patrón muy común es centrar un contenedor con ancho limitado:

``` html
<div class="max-w-md mx-auto">
    Contenido centrado horizontalmente.
</div>
```

`mx-auto` distribuye el espacio horizontal disponible a ambos lados
cuando el elemento tiene un ancho limitado.

### C. Space (`space-`): separación entre hijos

Controla el espacio entre los elementos hijos consecutivos de un
contenedor, en una dirección determinada.

``` html
<div class="space-y-4">
    <p>Primer elemento</p>
    <p>Segundo elemento</p>
    <p>Tercer elemento</p>
</div>
```

-   `space-y-4`: separación vertical.
-   `space-x-4`: separación horizontal.

**Diferencia para memorizar:**

-   `p-4`: espacio dentro del elemento.
-   `m-4`: espacio fuera del elemento.
-   `space-y-4`: separación vertical entre elementos hijos.

## 2.5 Tipografía y colores

### A. Tamaño del texto (`text-`)

  Clase         Función
  ------------- -------------------
  `text-xs`     Extra pequeño
  `text-sm`     Pequeño
  `text-base`   Normal
  `text-lg`     Grande
  `text-xl`     Extra grande
  `text-2xl`    Muy grande
  `text-3xl`    Más grande
  `text-4xl`    Título muy grande

Ejemplo:

``` html
<h1 class="text-4xl">Título principal</h1>
<p class="text-base">Párrafo normal.</p>
<span class="text-sm">Texto secundario.</span>
```

### B. Alineación del texto

  Clase            Función
  ---------------- ------------------------
  `text-left`      Alinear a la izquierda
  `text-center`    Centrar
  `text-right`     Alinear a la derecha
  `text-justify`   Justificar

Ejemplo:

``` html
<h1 class="text-3xl text-center">
    Bienvenido
</h1>
```

### C. Grosor de fuente (`font-`)

  Clase              Función
  ------------------ ---------------
  `font-thin`        Muy delgada
  `font-normal`      Normal
  `font-medium`      Grosor medio
  `font-semibold`    Seminegrita
  `font-bold`        Negrita
  `font-extrabold`   Extra negrita

Ejemplo:

``` html
<h1 class="text-3xl font-bold text-center">
    Nuestra tienda
</h1>
```

### D. Colores de texto y fondos

Tailwind ofrece familias de colores con escalas numéricas. En general,
los números bajos son tonos más claros y los altos son tonos más
oscuros.

Ejemplos:

-   `blue-100`: azul muy claro.
-   `blue-300`: azul claro.
-   `blue-500`: azul intermedio.
-   `blue-700`: azul oscuro.
-   `blue-900`: azul muy oscuro.

`text-` aplica color al texto:

``` html
<p class="text-blue-600">
    Texto azul.
</p>
```

`bg-` aplica color al fondo:

``` html
<div class="bg-blue-600">
    Contenedor azul.
</div>
```

También se pueden combinar:

``` html
<button class="bg-blue-600 text-white p-4">
    Comprar
</button>
```

Colores frecuentes:

-   `bg-white`: fondo blanco.
-   `bg-black`: fondo negro.
-   `bg-gray-100`: gris claro.
-   `bg-gray-900`: gris oscuro.
-   `text-red-500`: texto rojo.
-   `text-green-600`: texto verde.

## 2.6 Layout y alineación: Flex, Grid, justify, items y gap

### A. Flexbox (`flex`)

Flexbox organiza elementos en una fila o columna. Por defecto, `flex`
utiliza una dirección horizontal (`row`).

``` html
<div class="flex">
    <div>Tarjeta 1</div>
    <div>Tarjeta 2</div>
    <div>Tarjeta 3</div>
</div>
```

Direcciones:

  Clase                Función
  -------------------- ------------------------------
  `flex-row`           Organiza horizontalmente
  `flex-col`           Organiza verticalmente
  `flex-row-reverse`   Invierte el orden horizontal
  `flex-col-reverse`   Invierte el orden vertical

Ejemplo:

``` html
<div class="flex flex-col">
    <div>Primero</div>
    <div>Segundo</div>
    <div>Tercero</div>
</div>
```

### B. Justificación (`justify-`)

Controla la distribución de los elementos en el eje principal.

  Clase               Función
  ------------------- --------------------------------------------
  `justify-start`     Al inicio
  `justify-center`    Al centro
  `justify-end`       Al final
  `justify-between`   Distribuye dejando espacio entre elementos
  `justify-around`    Deja espacio alrededor de cada elemento
  `justify-evenly`    Distribuye espacios iguales

Ejemplo:

``` html
<div class="flex justify-between">
    <span>Logo</span>
    <span>Menú</span>
    <span>Perfil</span>
</div>
```

### C. Alineación (`items-`)

Controla la alineación de los elementos en el eje transversal.

  Clase             Función
  ----------------- ------------------------------
  `items-start`     Alinea al inicio
  `items-center`    Centra en el eje transversal
  `items-end`       Alinea al final
  `items-stretch`   Estira los elementos

Ejemplo:

``` html
<div class="flex items-center">
    <img src="logo.png" alt="Logo">
    <h1>Mi empresa</h1>
</div>
```

**Regla importante:** en `flex-row`, el eje principal es horizontal y el
transversal es vertical. Por tanto, `justify-center` centra
horizontalmente e `items-center` centra verticalmente. En `flex-col`,
los ejes se intercambian.

### D. Separación (`gap-`)

Establece la distancia entre elementos de un contenedor Flexbox o Grid.

``` html
<div class="flex gap-4">
    <button>Inicio</button>
    <button>Productos</button>
    <button>Contacto</button>
</div>
```

-   `gap-2`: separación pequeña.
-   `gap-4`: 16 px.
-   `gap-6`: 24 px.
-   `gap-8`: 32 px.
-   `gap-x-4`: separación horizontal.
-   `gap-y-4`: separación vertical.

### E. Grid (`grid`)

Grid permite organizar elementos en filas y columnas. Es muy útil para
catálogos, galerías y cuadrículas de tarjetas.

``` html
<div class="grid grid-cols-3 gap-4">

    <div class="bg-blue-200 p-4">Producto 1</div>
    <div class="bg-blue-200 p-4">Producto 2</div>
    <div class="bg-blue-200 p-4">Producto 3</div>

</div>
```

-   `grid`: activa Grid.
-   `grid-cols-3`: crea tres columnas.
-   `gap-4`: establece separación entre los elementos.

Clases frecuentes:

  Clase           Función
  --------------- --------------------------------
  `grid-cols-1`   Una columna
  `grid-cols-2`   Dos columnas
  `grid-cols-3`   Tres columnas
  `grid-cols-4`   Cuatro columnas
  `col-span-2`    Un elemento ocupa dos columnas

**Flex vs. Grid:**

-   Flex es ideal para organizar elementos en una dirección.
-   Grid es ideal para organizar elementos en filas y columnas.

## 2.7 Dimensiones, bordes y sombras

### A. Ancho (`w-`)

  Clase        Función
  ------------ ------------------------------------
  `w-full`     100% del ancho disponible
  `w-1/2`      50% del ancho disponible
  `w-1/3`      Un tercio del ancho disponible
  `w-1/4`      Un cuarto del ancho disponible
  `w-64`       16 rem en la escala predeterminada
  `w-screen`   Ancho del viewport

Ejemplo:

``` html
<div class="w-full bg-blue-500 p-4">
    Ocupo todo el ancho disponible.
</div>
```

### B. Altura (`h-`)

  -----------------------------------------------------------------------
  Clase                               Función
  ----------------------------------- -----------------------------------
  `h-16`                              4 rem en la escala predeterminada

  `h-32`                              8 rem

  `h-64`                              16 rem

  `h-full`                            100% de la altura del contenedor,
                                      si existe una altura definida

  `h-screen`                          100% de la altura del viewport
  -----------------------------------------------------------------------

Ejemplo:

``` html
<div class="w-full h-32 bg-blue-500">
    Contenedor
</div>
```

### C. Ancho máximo (`max-w-`)

Limita el ancho máximo de un elemento. Es útil para evitar que el
contenido se extienda demasiado en pantallas grandes.

  Clase          Función
  -------------- ------------------------------------
  `max-w-sm`     Ancho máximo pequeño
  `max-w-md`     Ancho máximo mediano
  `max-w-lg`     Ancho máximo grande
  `max-w-xl`     Ancho máximo extra grande
  `max-w-2xl`    42 rem en la escala predeterminada
  `max-w-full`   No supera el 100% disponible

Ejemplo:

``` html
<div class="max-w-xl mx-auto">
    Contenido centrado y con ancho limitado.
</div>
```

### D. Bordes redondeados (`rounded-`)

  Clase            Función
  ---------------- ---------------------------------------------
  `rounded-none`   Sin redondeo
  `rounded-sm`     Redondeo pequeño
  `rounded`        Redondeo normal
  `rounded-md`     Redondeo mediano
  `rounded-lg`     Redondeo grande
  `rounded-xl`     Redondeo extra grande
  `rounded-2xl`    Redondeo muy grande
  `rounded-full`   Radio máximo, útil para píldoras y círculos

Ejemplo:

``` html
<button class="rounded-lg bg-blue-600 text-white p-4">
    Comprar
</button>
```

### E. Sombras (`shadow-`)

  Clase           Función
  --------------- ---------------------
  `shadow-sm`     Sombra pequeña
  `shadow`        Sombra normal
  `shadow-md`     Sombra mediana
  `shadow-lg`     Sombra grande
  `shadow-xl`     Sombra extra grande
  `shadow-none`   Sin sombra

Ejemplo:

``` html
<div class="bg-white p-6 rounded-xl shadow-lg">
    <h2 class="text-xl font-bold">Producto destacado</h2>
    <p>Un producto de nuestra tienda.</p>
</div>
```

## 2.8 Ejemplo práctico: tarjeta de producto

Integra las utilidades de espaciado, tipografía, colores, dimensiones,
bordes y layout:

``` html
<div class="bg-white rounded-xl shadow-lg p-5 max-w-sm">

    <!-- Imagen del producto -->
    <div class="bg-gray-100 rounded-lg p-8 text-center">
        <img
            src="https://placehold.co/300x180"
            alt="Imagen de una camiseta"
            class="w-full h-40 object-contain"
        >
    </div>

    <!-- Información del producto -->
    <div class="mt-4 space-y-2">

        <span class="text-sm text-blue-600 font-semibold">
            NUEVO
        </span>

        <h2 class="text-2xl font-bold text-gray-900">
            Camiseta deportiva
        </h2>

        <p class="text-gray-500 text-sm">
            Camiseta cómoda para realizar actividades deportivas.
        </p>

        <p class="text-xl font-bold text-blue-600">
            $80.000
        </p>

    </div>

    <!-- Botones -->
    <div class="flex gap-3 mt-4">

        <button class="bg-blue-600 text-white rounded-lg p-3 flex-1">
            Comprar
        </button>

        <button class="border border-gray-300 rounded-lg p-3">
            Ver más
        </button>

    </div>

</div>
```

### Análisis de las clases

  Clase             Uso en la tarjeta
  ----------------- ---------------------------------------------------------
  `bg-white`        Fondo blanco
  `rounded-xl`      Esquinas redondeadas
  `shadow-lg`       Profundidad visual
  `p-5`             Espaciado interno
  `max-w-sm`        Limita el ancho
  `mt-4`            Separación superior
  `space-y-2`       Separa elementos hijos verticalmente
  `text-2xl`        Tamaño del título
  `font-bold`       Negrita
  `text-gray-500`   Texto secundario
  `flex`            Organiza los botones
  `gap-3`           Separa los botones
  `flex-1`          Permite que el primer botón ocupe el espacio disponible

### Resumen de clases esenciales

  Categoría           Clases
  ------------------- -----------------------------------------------------
  Espaciado interno   `p-4`, `px-4`, `py-4`
  Espaciado externo   `m-4`, `mt-4`, `mb-4`, `mx-auto`
  Separación          `space-y-4`, `gap-4`
  Texto               `text-xl`, `text-center`, `text-blue-600`
  Grosor              `font-normal`, `font-semibold`, `font-bold`
  Fondos              `bg-white`, `bg-gray-100`, `bg-blue-600`
  Distribución        `flex`, `flex-col`, `flex-row`, `grid`
  Alineación          `justify-center`, `justify-between`, `items-center`
  Columnas            `grid-cols-2`, `grid-cols-3`
  Dimensiones         `w-full`, `h-screen`, `max-w-xl`
  Bordes              `rounded-lg`, `rounded-full`
  Sombras             `shadow-md`, `shadow-lg`

### Qué debes recordar del módulo 2

-   Tailwind permite aplicar estilos combinando clases de utilidad.
-   El CDN se coloca dentro de `<head>`.
-   `p-` es espacio interno; `m-` es espacio externo; `space-` separa
    hijos.
-   `text-` controla tamaño, alineación y color del texto según la clase
    concreta.
-   `font-` controla el grosor de la fuente.
-   `bg-` controla el fondo.
-   `flex` organiza elementos en una dirección.
-   `grid` organiza elementos en filas y columnas.
-   `justify-` controla el eje principal y `items-` el eje transversal.
-   `gap-` separa elementos.
-   `w-`, `h-` y `max-w-` controlan dimensiones.
-   `rounded-` redondea bordes y `shadow-` agrega sombras.

------------------------------------------------------------------------

# Módulo 3: Mobile-First y diseño Responsive - 30 minutos

## 3.1 Qué es Responsive Design

Responsive Design o diseño adaptable es una técnica que permite que una
página web ajuste su distribución y dimensiones según el tamaño de
pantalla.

Por ejemplo, un catálogo puede mostrar:

-   Una columna en un celular.
-   Dos columnas en una tablet.
-   Tres o cuatro columnas en un computador.

El objetivo es que el contenido sea cómodo de leer y utilizar en
diferentes dispositivos.

## 3.2 Qué significa Mobile-First

Mobile-First significa diseñar primero para dispositivos móviles y luego
adaptar progresivamente el diseño a pantallas más grandes.

Orden de trabajo:

1.  Construir el diseño base para móvil.
2.  Adaptarlo a tablet.
3.  Adaptarlo a computador y pantallas grandes.

¿Por qué hacerlo así?

-   Los móviles tienen menos espacio disponible.
-   Obliga a priorizar el contenido importante.
-   Permite construir una estructura sencilla que luego se amplía.
-   Ayuda a evitar diseños que solo funcionan en computadores.

**Regla de oro:** en Tailwind, las clases sin prefijo forman el diseño
base. Los prefijos de breakpoint agregan o modifican estilos a partir de
determinados anchos mínimos.

## 3.3 Breakpoints de Tailwind

Un breakpoint es un ancho de pantalla a partir del cual se aplica una
determinada variante responsive.

Breakpoints predeterminados de Tailwind CSS 3:

  Prefijo         Ancho mínimo Referencia orientativa
  ------------- -------------- --------------------------------
  Sin prefijo             0 px Diseño base, normalmente móvil
  `sm:`                 640 px Móvil grande
  `md:`                 768 px Tablet
  `lg:`                1024 px Portátil
  `xl:`                1280 px Escritorio
  `2xl:`               1536 px Pantalla grande

**Importante:** son anchos mínimos, no máximos. Por ejemplo, `md:` se
aplica desde 768 px en adelante, también en pantallas de computador.

## 3.4 Patrones responsive fundamentales

### A. Cambiar la cantidad de columnas

``` html
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4">

    <article class="bg-white p-4 rounded-lg">
        Producto 1
    </article>

    <article class="bg-white p-4 rounded-lg">
        Producto 2
    </article>

    <article class="bg-white p-4 rounded-lg">
        Producto 3
    </article>

    <article class="bg-white p-4 rounded-lg">
        Producto 4
    </article>

</div>
```

Comportamiento:

  Ancho               Columnas
  ----------------- ----------
  Menos de 640 px            1
  Desde 640 px               2
  Desde 1024 px              3
  Desde 1280 px              4

### B. Cambiar la dirección de Flexbox

En móvil, una imagen y su descripción pueden aparecer una debajo de la
otra. En pantallas más grandes pueden aparecer lado a lado.

``` html
<div class="flex flex-col md:flex-row gap-4">

    <img
        src="https://placehold.co/300x200"
        alt="Producto"
        class="w-full md:w-1/2"
    >

    <div class="w-full md:w-1/2">
        <h2 class="text-2xl font-bold">
            Producto destacado
        </h2>

        <p>
            Descripción del producto.
        </p>
    </div>

</div>
```

Interpretación:

-   `flex-col`: dirección vertical en el diseño base.
-   `md:flex-row`: desde 768 px cambia a dirección horizontal.
-   `w-full`: ocupa todo el ancho disponible.
-   `md:w-1/2`: desde 768 px ocupa la mitad del ancho disponible.

### C. Cambiar el tamaño del texto

``` html
<h1 class="text-2xl md:text-4xl lg:text-5xl font-bold">
    Bienvenido a nuestra tienda
</h1>
```

-   Menos de 768 px: `text-2xl`.
-   Desde 768 px: `text-4xl`.
-   Desde 1024 px: `text-5xl`.

### D. Cambiar el espaciado

``` html
<section class="p-4 md:p-8 lg:p-12">

    <h2 class="text-xl md:text-3xl">
        Nuestros servicios
    </h2>

</section>
```

-   Móvil: padding de 16 px.
-   Desde 768 px: padding de 32 px.
-   Desde 1024 px: padding de 48 px.

### E. Ocultar y mostrar elementos

Clases principales:

-   `hidden`: oculta el elemento.
-   `block`: muestra el elemento como bloque.
-   `inline`: muestra el elemento en línea.
-   `flex`: muestra el elemento con Flexbox.

Ejemplo:

``` html
<!-- Visible en móvil y oculto desde md -->
<div class="block md:hidden">
    Menú móvil
</div>

<!-- Oculto en móvil y visible desde md -->
<div class="hidden md:block">
    Menú de escritorio
</div>
```

  Pantalla     Menú móvil   Menú de escritorio
  ------------ ------------ --------------------
  Móvil        Visible      Oculto
  Tablet       Oculto       Visible
  Computador   Oculto       Visible

Este patrón puede servir para presentar estructuras de navegación
distintas según el espacio disponible. Si el menú necesita abrirse o
cerrarse, se requiere una solución de interacción adicional; estas
clases por sí solas solo controlan la presentación responsive.

## 3.5 Proyecto práctico: tienda responsive completa

Este ejercicio combina HTML semántico, Tailwind y Mobile-First:

``` html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Tienda Responsive</title>

    <!-- Conexión de Tailwind mediante CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
</head>

<body class="bg-gray-100">

    <!-- ENCABEZADO -->
    <header class="bg-white shadow-md p-4">

        <div class="max-w-6xl mx-auto flex justify-between items-center">

            <h1 class="text-2xl font-bold text-blue-600">
                Kora Store
            </h1>

            <!-- Navegación de escritorio -->
            <nav class="hidden md:flex gap-6">
                <a href="#inicio">Inicio</a>
                <a href="#productos">Productos</a>
                <a href="#contacto">Contacto</a>
            </nav>

            <!-- Elemento visible en móvil -->
            <span class="md:hidden text-gray-600">
                Menú
            </span>

        </div>

    </header>

    <!-- CONTENIDO PRINCIPAL -->
    <main class="max-w-6xl mx-auto p-4 md:p-8">

        <!-- PRESENTACIÓN -->
        <section id="inicio" class="text-center mb-8">

            <h2 class="text-2xl md:text-4xl font-bold">
                Nuestros productos
            </h2>

            <p class="text-gray-500 mt-2">
                Encuentra los mejores productos.
            </p>

        </section>

        <!-- CATÁLOGO -->
        <section id="productos">

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">

                <!-- PRODUCTO 1 -->
                <article class="bg-white rounded-xl shadow-md p-4">

                    <img
                        src="https://placehold.co/400x250"
                        alt="Camiseta deportiva"
                        class="w-full h-48 object-cover rounded-lg"
                    >

                    <h3 class="text-xl font-bold mt-4">
                        Camiseta deportiva
                    </h3>

                    <p class="text-gray-500 mt-2">
                        Camiseta cómoda y moderna.
                    </p>

                    <p class="text-blue-600 font-bold text-xl mt-3">
                        $80.000
                    </p>

                    <button class="bg-blue-600 text-white p-3 rounded-lg w-full mt-4">
                        Comprar
                    </button>

                </article>

                <!-- PRODUCTO 2 -->
                <article class="bg-white rounded-xl shadow-md p-4">

                    <img
                        src="https://placehold.co/400x250"
                        alt="Zapatos deportivos"
                        class="w-full h-48 object-cover rounded-lg"
                    >

                    <h3 class="text-xl font-bold mt-4">
                        Zapatos deportivos
                    </h3>

                    <p class="text-gray-500 mt-2">
                        Comodidad para todos los días.
                    </p>

                    <p class="text-blue-600 font-bold text-xl mt-3">
                        $150.000
                    </p>

                    <button class="bg-blue-600 text-white p-3 rounded-lg w-full mt-4">
                        Comprar
                    </button>

                </article>

                <!-- PRODUCTO 3 -->
                <article class="bg-white rounded-xl shadow-md p-4">

                    <img
                        src="https://placehold.co/400x250"
                        alt="Mochila deportiva"
                        class="w-full h-48 object-cover rounded-lg"
                    >

                    <h3 class="text-xl font-bold mt-4">
                        Mochila deportiva
                    </h3>

                    <p class="text-gray-500 mt-2">
                        Ideal para tus actividades.
                    </p>

                    <p class="text-blue-600 font-bold text-xl mt-3">
                        $100.000
                    </p>

                    <button class="bg-blue-600 text-white p-3 rounded-lg w-full mt-4">
                        Comprar
                    </button>

                </article>

            </div>

        </section>

        <!-- INFORMACIÓN COMPLEMENTARIA -->
        <aside class="bg-blue-100 p-6 rounded-xl mt-8">

            <h2 class="font-bold text-xl">
                Promoción especial
            </h2>

            <p class="mt-2">
                Obtén descuentos en tu primera compra.
            </p>

        </aside>

    </main>

    <!-- PIE DE PÁGINA -->
    <footer id="contacto" class="bg-gray-900 text-white text-center p-6 mt-8">

        <p>© 2026 Kora Store</p>

        <p class="text-gray-400 text-sm mt-2">
            Todos los derechos reservados.
        </p>

    </footer>

</body>
</html>
```

### Análisis de las clases responsive del proyecto

  -----------------------------------------------------------------------
  Código                              Comportamiento
  ----------------------------------- -----------------------------------
  `hidden md:flex`                    Oculta el menú en móvil y lo
                                      muestra con Flexbox desde `md`.

  `md:hidden`                         Oculta el elemento desde `md`.

  `grid-cols-1`                       Una columna como diseño base.

  `sm:grid-cols-2`                    Dos columnas desde 640 px.

  `lg:grid-cols-3`                    Tres columnas desde 1024 px.

  `p-4 md:p-8`                        Aumenta el padding desde 768 px.

  `text-2xl md:text-4xl`              Aumenta el tamaño del título desde
                                      768 px.

  `max-w-6xl mx-auto`                 Limita y centra el contenido.
  -----------------------------------------------------------------------

Ejemplo para interpretar:

``` html
<div class="text-sm md:text-xl lg:text-3xl">
    Hola mundo
</div>
```

-   Menos de 768 px: texto pequeño.
-   Desde 768 px: texto extra grande.
-   Desde 1024 px: texto aún mayor.

Las clases responsive no se aplican todas al mismo tiempo: el navegador
utiliza la clase base y las variantes cuyos breakpoints se han
alcanzado.

## 3.6 Errores comunes en Responsive

### Error 1: diseñar solamente para computador

Una cuadrícula de cuatro columnas puede hacer que las tarjetas queden
demasiado pequeñas en celulares.

Solución:

``` html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4">
```

### Error 2: olvidar viewport

Solución:

``` html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Error 3: pensar que `md:` solo se aplica a tablets

`md:` comienza en 768 px y sigue aplicándose en anchos superiores, salvo
que otra variante posterior modifique la misma propiedad.

### Error 4: no limitar el ancho del contenido

Un párrafo demasiado ancho en pantallas grandes puede ser difícil de
leer.

Solución:

``` html
<section class="max-w-4xl mx-auto">
    Contenido de la página.
</section>
```

### Error 5: confundir Mobile-First con ocultar contenido

Mobile-First no significa eliminar contenido en móviles. Significa
reorganizarlo para que sea cómodo de utilizar.

### Qué debes recordar del módulo 3

-   Responsive Design adapta el diseño a diferentes pantallas.
-   Mobile-First comienza por el diseño móvil.
-   Las clases sin prefijo son la base.
-   `sm:` empieza en 640 px.
-   `md:` empieza en 768 px.
-   `lg:` empieza en 1024 px.
-   `xl:` empieza en 1280 px.
-   Los breakpoints son anchos mínimos.
-   Se pueden adaptar columnas, dirección, tamaños, espaciados y
    visibilidad.

------------------------------------------------------------------------

# Módulo 4: Consejos de oro para el frontend - 20 minutos

## 4.1 Orden correcto para construir una página

No empieces agregando clases aleatoriamente. Sigue un proceso:

1.  **Analiza el diseño:** identifica encabezado, navegación, contenido,
    secciones y pie de página.
2.  **Construye la estructura semántica:** utiliza `header`, `nav`,
    `main`, `section`, `article`, `aside` y `footer` donde corresponda.
3.  **Organiza los contenedores:** decide cuándo utilizar Flexbox o
    Grid.
4.  **Aplica los estilos:** agrega espaciados, colores, tipografía,
    dimensiones, bordes y sombras.
5.  **Adapta el diseño:** comienza por móvil y agrega `sm:`, `md:`,
    `lg:` y `xl:` cuando sea necesario.
6.  **Comprueba el resultado:** revisa varios anchos y verifica que el
    contenido no se desborde.

## 4.2 Buenas prácticas de código

### A. Utiliza etiquetas semánticas

Evita construir toda la página con elementos genéricos si existen
etiquetas más descriptivas.

Menos claro:

``` html
<div>
    <div>Mi tienda</div>
    <div>Mis productos</div>
    <div>Contacto</div>
</div>
```

Más claro:

``` html
<header>
    <h1>Mi tienda</h1>
</header>

<main>
    <section>
        <h2>Mis productos</h2>
    </section>
</main>

<footer>
    Contacto
</footer>
```

### B. Mantén una jerarquía de títulos

-   `<h1>`: título principal de la página.
-   `<h2>`: título de una sección.
-   `<h3>`: subtítulo o contenido dentro de una sección.

No elijas un encabezado solamente por su tamaño visual; el nivel debe
reflejar la jerarquía del contenido.

### C. Utiliza nombres descriptivos

Mejor:

``` html
<section id="productos-destacados">
```

Menos descriptivo:

``` html
<section id="sec1">
```

### D. Mantén consistencia

Si tienes varias tarjetas de productos, procura que compartan la misma
estructura y criterios de espaciado, tipografía y botones.

### E. Utiliza texto alternativo en imágenes

``` html
<img
    src="producto.jpg"
    alt="Camiseta deportiva azul"
    class="w-full rounded-lg"
>
```

El atributo `alt` describe la imagen cuando no puede visualizarse y
ayuda a las personas que utilizan lectores de pantalla. Si una imagen es
puramente decorativa, puede utilizarse `alt=""`.

## 4.3 Errores comunes que debes evitar en el examen

  -----------------------------------------------------------------------
  Error                               Solución
  ----------------------------------- -----------------------------------
  Olvidar el CDN                      Agregarlo dentro de `<head>`.

  Olvidar viewport                    Agregar la etiqueta meta
                                      correspondiente.

  Usar solamente `div`                Incorporar etiquetas semánticas
                                      cuando correspondan.

  Confundir padding y margin          Recordar: interno vs. externo.

  Confundir `justify` e `items`       Recordar: eje principal
                                      vs. transversal.

  Usar Grid sin definir columnas      Definir `grid-cols-*` según el
                                      diseño.

  Usar demasiados tamaños rígidos     Preferir anchos flexibles cuando
                                      corresponda.

  No probar en móvil                  Comprobar diferentes anchos de
                                      pantalla.

  Usar mal los breakpoints            Recordar que son anchos mínimos.

  Utilizar encabezados por su tamaño  Respetar la jerarquía semántica.
  -----------------------------------------------------------------------

## 4.4 Pensar como desarrollador frontend

Cuando recibas un diseño, pregúntate:

1.  ¿Qué elementos son encabezados, secciones y artículos?
2.  ¿Qué elementos deben aparecer juntos?
3.  ¿Necesito Flexbox o Grid?
4.  ¿Qué elementos necesitan espacio interno?
5.  ¿Qué elementos necesitan separación externa?
6.  ¿Cómo se verá en una pantalla pequeña?
7.  ¿Qué debe cambiar cuando aumenta el ancho?

Un buen desarrollador no memoriza miles de clases: entiende qué necesita
conseguir y selecciona las utilidades adecuadas.

------------------------------------------------------------------------

# Chuleta de repaso

## HTML semántico

  Etiqueta    Recuerda
  ----------- --------------------------
  `header`    Encabezado
  `nav`       Navegación
  `main`      Contenido principal
  `section`   Agrupación temática
  `article`   Contenido independiente
  `aside`     Contenido complementario
  `footer`    Pie de página

## Tailwind CSS

  Familia      Recuerda
  ------------ -------------------------------------
  `p-`         Padding
  `m-`         Margin
  `space-`     Espacio entre hijos
  `text-`      Tamaño, alineación o color de texto
  `font-`      Grosor de fuente
  `bg-`        Fondo
  `flex`       Flexbox
  `grid`       Grid
  `justify-`   Eje principal
  `items-`     Eje transversal
  `gap-`       Separación
  `w-`         Ancho
  `h-`         Altura
  `max-w-`     Ancho máximo
  `rounded-`   Bordes redondeados
  `shadow-`    Sombras

## Responsive

  Prefijo         Ancho mínimo
  ------------- --------------
  Sin prefijo             Base
  `sm:`                 640 px
  `md:`                 768 px
  `lg:`                1024 px
  `xl:`                1280 px
  `2xl:`               1536 px

**Patrón fundamental:**

``` html
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
```

Una columna en el diseño base, dos desde `md` y tres desde `lg`.

------------------------------------------------------------------------

# Evaluaciones de práctica

Responde sin consultar la guía y luego revisa las respuestas.

## Evaluación 1: HTML semántico

**1. ¿Cuál es la función principal de `<main>`?**

-   A. Contener el menú de navegación.
-   B. Contener el contenido principal de la página.
-   C. Mostrar información complementaria.

**2. Tienes un blog con cinco noticias independientes. ¿Qué etiqueta
utilizarías para cada noticia?**

-   A. `<section>`.
-   B. `<aside>`.
-   C. `<article>`.

**3. ¿Cuál es una ventaja del HTML semántico frente al uso exclusivo de
`<div>`?**

-   A. Hace automáticamente más bonita la página.
-   B. Mejora la comprensión de la estructura y facilita la
    accesibilidad.
-   C. Garantiza que la página cargue más rápido.

```{=html}
<details>
```
```{=html}
<summary>
```
Ver respuestas de la evaluación 1
```{=html}
</summary>
```
1.  B.  
2.  C.  
3.  B.  

```{=html}
</details>
```
## Evaluación 2: Tailwind CSS

**1. ¿Qué hace `p-4`?**

-   A. Agrega margen externo de 16 px.
-   B. Agrega espaciado interno de 16 px.
-   C. Establece un ancho de 16 px.

**2. Quieres colocar tres tarjetas horizontalmente con separación. ¿Qué
combinación es adecuada?**

-   A. `flex gap-4`.
-   B. `flex-col p-4`.
-   C. `grid-cols-1`.

**3. ¿Qué hace `justify-between`?**

-   A. Centra los elementos verticalmente.
-   B. Coloca los elementos al final.
-   C. Distribuye el espacio entre los elementos en el eje principal.

**4. ¿Qué clase limita el ancho máximo de un contenedor?**

-   A. `w-full`.
-   B. `max-w-xl`.
-   C. `h-screen`.

**5. ¿Qué hace `rounded-full`?**

-   A. Aplica un radio de borde máximo.
-   B. Agrega una sombra circular.
-   C. Establece el ancho al 100%.

```{=html}
<details>
```
```{=html}
<summary>
```
Ver respuestas de la evaluación 2
```{=html}
</summary>
```
1.  B.  
2.  A.  
3.  C.  
4.  B.  
5.  A.  

```{=html}
</details>
```
## Evaluación 3: Responsive Design

**1. ¿Qué significa Mobile-First?**

-   A. Diseñar primero para computadores.
-   B. Diseñar primero para móviles y luego adaptar a pantallas grandes.
-   C. Ocultar los elementos en dispositivos móviles.

**2. ¿A partir de qué ancho se aplica `md:` en Tailwind CSS 3?**

-   A. 640 px.
-   B. 768 px.
-   C. 1024 px.

**3. ¿Qué hace `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`?**

-   A. Una columna en móvil, dos desde `md` y tres desde `lg`.
-   B. Tres columnas en móvil y una en escritorio.
-   C. Siempre mantiene tres columnas.

**4. ¿Qué hace `hidden md:block`?**

-   A. Oculta el elemento en todas las pantallas.
-   B. Lo muestra en móviles y lo oculta en tablets.
-   C. Lo oculta en móvil y lo muestra desde 768 px.

**5. ¿Qué combinación coloca dos elementos en columna en móvil y en fila
desde tablet?**

-   A. `flex flex-col md:flex-row`.
-   B. `grid grid-cols-3`.
-   C. `flex justify-between`.

```{=html}
<details>
```
```{=html}
<summary>
```
Ver respuestas de la evaluación 3
```{=html}
</summary>
```
1.  B.  
2.  B.  
3.  A.  
4.  C.  
5.  A.  

```{=html}
</details>
```
## Evaluación final: simulacro de 10 preguntas

**1. ¿Cuál es la etiqueta que contiene el contenido principal?**

-   A. `header`.
-   B. `main`.
-   C. `aside`.

**2. ¿Cuál es la diferencia entre `article` y `section`?**

-   A. Son exactamente iguales.
-   B. `article` representa contenido independiente y `section` agrupa
    contenido temático.
-   C. `section` solo sirve para imágenes.

**3. ¿Dónde se coloca el CDN de Tailwind?**

-   A. Dentro de `head`.
-   B. Dentro de `footer`.
-   C. Dentro de `main`.

**4. ¿Qué hace `mx-auto`?**

-   A. Agrega margen vertical.
-   B. Centra horizontalmente mediante márgenes automáticos.
-   C. Establece el ancho completo.

**5. ¿Qué hace `flex items-center`?**

-   A. Activa Flexbox y alinea los elementos en el eje transversal.
-   B. Crea tres columnas.
-   C. Agrega espacio interno.

**6. ¿Qué significa `grid-cols-3`?**

-   A. Tres filas.
-   B. Tres columnas.
-   C. Tres píxeles.

**7. ¿Qué hace `shadow-lg`?**

-   A. Agrega una sombra grande.
-   B. Redondea las esquinas.
-   C. Agrega un borde azul.

**8. ¿Cuál es el breakpoint predeterminado de `lg` en Tailwind CSS 3?**

-   A. 768 px.
-   B. 1024 px.
-   C. 1280 px.

**9. ¿Qué hace `grid-cols-1 md:grid-cols-2`?**

-   A. Dos columnas en móvil y una en tablet.
-   B. Una columna en móvil y dos desde `md`.
-   C. Siempre una columna.

**10. ¿Cuál es el enfoque Mobile-First?**

-   A. Construir primero para móviles.
-   B. Construir primero para pantallas grandes.
-   C. Eliminar elementos en móviles.

```{=html}
<details>
```
```{=html}
<summary>
```
Ver respuestas del simulacro final
```{=html}
</summary>
```
  Pregunta   Respuesta
  ---------- -----------
  1          B
  2          B
  3          A
  4          B
  5          A
  6          B
  7          A
  8          B
  9          B
  10         A

**Autoevaluación orientativa:**

-   9-10 respuestas correctas: excelente dominio.
-   7-8: buen nivel; repasa los errores.
-   5-6: necesitas reforzar algunos conceptos.
-   0-4: vuelve a estudiar los módulos y practica los ejemplos.

```{=html}
</details>
```

------------------------------------------------------------------------

# Checklist antes del examen

Utiliza esta lista para comprobar que puedes realizar cada tarea sin
mirar la solución:

-   [ ] Puedo escribir la estructura base de HTML5.
-   [ ] Sé para qué sirven `head`, `body`, `title` y `viewport`.
-   [ ] Distingo `header`, `nav`, `main`, `section`, `article`, `aside`
    y `footer`.
-   [ ] Entiendo la diferencia entre `section` y `article`.
-   [ ] Sé conectar Tailwind mediante CDN.
-   [ ] Distingo padding, margin y space.
-   [ ] Sé aplicar tamaños, colores y grosores de texto.
-   [ ] Puedo construir una fila con Flexbox.
-   [ ] Puedo alinear elementos con `justify-` e `items-`.
-   [ ] Puedo crear una cuadrícula con Grid.
-   [ ] Sé controlar ancho, altura, ancho máximo, bordes y sombras.
-   [ ] Entiendo los breakpoints `sm:`, `md:`, `lg:` y `xl:`.
-   [ ] Puedo construir un diseño Mobile-First.
-   [ ] Puedo adaptar una cuadrícula a móvil, tablet y computador.
-   [ ] Puedo construir una página completa combinando HTML semántico y
    Tailwind.

------------------------------------------------------------------------

## Recomendación final de estudio

Para prepararte, realiza este ejercicio desde cero:

1.  Construye una página de una tienda con encabezado, navegación,
    contenido principal y pie de página.
2.  Crea una sección de productos con tres tarjetas semánticas.
3.  Diseña cada tarjeta utilizando padding, margin, colores, tipografía,
    bordes y sombras.
4.  Organiza el catálogo con Grid.
5.  Adapta el catálogo para mostrar una columna en móvil, dos en tablet
    y tres en escritorio.
6.  Revisa el resultado en diferentes anchos de pantalla.

**La meta no es memorizar todo el código, sino comprender por qué
utilizas cada etiqueta y cada clase.**

¡Éxitos en tu examen!
