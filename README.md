# PFO1 - Landing Page de Portafolio

Landing page personal desarrollada para la materia **Front End** de la Tecnicatura en Programacion.

Presenta mi perfil como Desarrollador Backend Jr., mis habilidades tecnicas, una seccion personal ("Cafe & Codigo") y un formulario de contacto.

- **Autor:** Jairo Calla
- **GitHub:** https://github.com/JNCallaGiron
- **URL publicada (Vercel):** https://pfo-1-front-end-cc49.vercel.app/

> Reemplazar la URL de Vercel por la URL real luego del deploy.

## Descripcion

Sitio de una sola pagina (`index.html` + `css/styles.css`, sin JavaScript, segun lo pedido en la consigna) construido con HTML semantico y CSS propio.

Incluye:

- `header` con navegacion fija (sticky) y enlace a GitHub.
- `main` con las secciones:
  - Inicio (hero)
  - Sobre mi
  - Habilidades
  - Cafe & Codigo
  - Contacto (formulario)
- `footer` con enlace de contacto secundario a GitHub.

## Decisiones de diseno

### Paleta

Se utilizaron verdes pastel:

- `#F4F8F1`
- `#E6F0E1`
- `#C9E4C5`
- `#7FA687`
- `#2F5D3A`
- `#1F3D27`

Combinados con un acento cafe:

- `#8B5E3C`

La paleta utiliza tonos verdes y cafe como guino al logo y a la identidad visual de Java, representada tradicionalmente mediante una taza de cafe.

Todos los valores estan centralizados en variables CSS (`:root`) para mantener consistencia y facilitar futuros cambios.

### Tipografia

Se utilizaron tres tipografias vinculadas desde Google Fonts:

- `Fraunces`: para titulos y elementos destacados.
- `Manrope`: para el texto de lectura.
- `JetBrains Mono`: para el elemento estilo terminal y las etiquetas de tecnologias.

### Elemento distintivo

El hero incluye una tarjeta estilo terminal llamada `perfil.sh`, que resume el perfil mediante comandos simulados:

- `whoami`
- `stack --list`
- `estado`

Este recurso busca mantener coherencia con la identidad de un desarrollador Backend orientado a Java.

Tambien incluye un cursor parpadeante realizado unicamente con CSS.

### Grid y Flexbox

Se utilizo **CSS Grid** para la maquetacion principal de las secciones:

- Hero de dos columnas.
- Grid de tarjetas de habilidades.
- Columnas en las secciones "Sobre mi" y "Contacto".

Se utilizo **Flexbox** para alineaciones internas de los componentes:

- Barra de navegacion.
- Etiquetas de tecnologias.
- Pie de pagina.
- Distribucion de elementos dentro de diferentes componentes.

### Responsive

El sitio fue desarrollado con un enfoque mobile-first.

Se utilizaron:

- `clamp()` para tipografia y espaciados fluidos.
- `grid-template-columns` adaptables.
- Breakpoints en 780px, 860px y 900px.
- Menu de navegacion mobile realizado solamente con CSS.
- Checkbox oculto y `label` para controlar el menu sin utilizar JavaScript.

### Animaciones y transiciones

El sitio incluye las siguientes animaciones:

- Entrada escalonada del hero mediante `fadeInUp`.
- Cursor de terminal parpadeante mediante `blink`.
- Taza de cafe flotando suavemente mediante `float`.
- Transiciones en hover de botones.
- Transiciones en tarjetas de habilidades.
- Subrayado animado en enlaces de navegacion.

Tambien se respeta `prefers-reduced-motion` para desactivar las animaciones cuando el usuario lo prefiera.

### Accesibilidad

Se tuvieron en cuenta los siguientes aspectos:

- Imagenes con atributo `alt` descriptivo.
- `aria-label` en el enlace a GitHub.
- `aria-label` en la navegacion.
- Secciones con `aria-labelledby`.
- Encabezados asociados a sus respectivas secciones.
- `label` asociado a cada campo del formulario mediante `for` e `id`.

## Imagenes

El proyecto incluye dos ilustraciones:

- `images/coffee-cup.svg`: taza de cafe como referencia visual a Java.
- `images/avatar.svg`: avatar ilustrado en tonos verdes.

Ambas ilustraciones son vectores SVG codificados manualmente para este proyecto.

No se utilizaron fotografias ni imagenes generadas por inteligencia artificial.

## Declaracion de uso de IA

Se utilizo **Claude (Anthropic, chat web)** como asistente durante el desarrollo de este PFO1.

### Para que se utilizo

La IA se utilizo como apoyo para:

- Redactar la estructura HTML semantica.
- Desarrollar estilos CSS.
- Crear variables CSS.
- Aplicar Grid y Flexbox.
- Implementar animaciones.
- Desarrollar el disenio responsive.
- Crear los dos SVG decorativos.
- Organizar el contenido a partir del resumen de clase y los datos del CV.

### Plan o version utilizada

Se utilizo el plan gratuito de Claude.ai mediante su interfaz de chat.

### Experiencia previa

Se manejaban conceptos basicos de HTML y CSS vistos durante el curso, entre ellos:

- Etiquetas semanticas.
- Flexbox.
- CSS Grid.
- Formularios.
- Estilos CSS basicos.

Este proyecto representa una de las primeras experiencias desarrollando una landing page completa con animaciones, responsive design y un sistema de variables CSS.

### Revision y adaptacion personal

Durante el desarrollo se realizaron las siguientes revisiones y adaptaciones:

- Se verifico el cumplimiento de los requisitos tecnicos de la consigna.
- Se comprobo la presencia de `DOCTYPE`.
- Se utilizaron `header`, `nav`, `main` y `footer`.
- Se vincularon tipografias desde Google Fonts.
- Se implementaron CSS Grid y Flexbox.
- Se utilizaron imagenes con atributo `alt`.
- Se incluyeron `label` en los campos del formulario.
- Se implementaron animaciones.
- Se incluyo un enlace al perfil de GitHub.
- Se revisaron y ajustaron los textos de "Sobre mi" para que reflejaran correctamente la informacion del CV.
- Se probo el sitio en resolucion de escritorio y mobile.
- Se reviso el funcionamiento del disenio responsive.
- Se confirmo la paleta de colores verde pastel.
- Se eligio el concepto de la taza de cafe como referencia visual a Java.

### Pendiente

Queda pendiente:

- Reemplazar la URL de ejemplo de Vercel por la URL real luego del deploy.
- Opcionalmente, reemplazar el avatar ilustrado por una fotografia real.

## Estructura del proyecto

```text
pfo1-landing/
│
├── index.html
│
├── css/
│   └── styles.css
│
├── images/
│   ├── coffee-cup.svg
│   └── avatar.svg
│
└── README.md