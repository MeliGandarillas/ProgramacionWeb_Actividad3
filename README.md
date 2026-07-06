# Acordeón reutilizable con libreria en JavaScript
## Instituto Tecnológico Nacional de México - Instituto Tecnológico de Oaxaca

**Carrera:** Ingeniería en Sistemas Computacionales
**Materia:** Programación Web
**Unidad:** Unidad 2
**Docente:** Martínez Nieto Adelina
**Alumna:** Gandarillas Melissa
**Horario:** 10:00 - 13:00 hrs.
**Fecha de entrega:** 05 de julio del 2026

**Componente visual interactivo:** Acordeón (secciones expandibles).

## Qué problema resuelve

Este componente permite mostrar el contenido organizado por secciones mismas que el usuario puede abrir y cerrar dando clic en el encabezado actuando este como botón.
En la actividad 2 de Programación Web hicimos un formulario de registro de alumnos con validaciones (correo, teléfono, CURP, contraseña, edad). El problema es que para el usuario muchas veces no queda claro como funcionan estas reglas, por ejemplo: El formato de la CURP o qué necesita su contraseña para considerarse segura.
Un acordeón resuelve eso: en vez de saturar y hacer bochornoso el formulario al dar explicaciones o tener que explicarlo todo en un solo bloque, cada duda o cada requisito se acomoda en su propia sección para que el usuario pueda visualizar solo la que necesita.
Además, el componente es reutilizable para otros posibles formularios a desarrollar. La misma función sirve para cualquier otro conjunto de secciones, solo cambia lo que se le manda como parámetro.

## Instalación

Para usar el componente en cualquier otro proyecto HTML simplemente incluimos el CSS y el JS:

```html
<link rel="stylesheet" href="css/acordeon.css">
```

```html
<script src="js/acordeon.js"></script>
```

No requiere ninguna librería o dependencia externa.

## Uso

Se necesita un contenedor vacío en el HTML, con un id:

```html
<div id="acordeonDudas"></div>
```

Y luego se llama la función `crearAcordeon`, mandándole tres cosas: dónde se va a dibujar, qué contenido va a mostrar, y cómo se debe comportar.

```javascript
let contenedorDudas = "#acordeonDudas";
let posiblesDudas = [
    { titulo: "¿Qué formato debe tener mi CURP?", contenido: "Debe tener exactamente 18 caracteres alfanuméricos: 4 letras, 6 números de tu fecha de nacimiento, 6 letras más y 2 caracteres finales. Ejemplo: GARM000514HOCNXL05." },
    { titulo: "¿Por qué me pide ser mayor de edad?", contenido: "El registro está diseñado para estudiantes de 18 años o más. La edad se calcula automáticamente a partir de tu fecha de nacimiento." },
    { titulo: "¿Cómo debo escribir mi teléfono?", contenido: "Debe contener exactamente 10 dígitos numéricos. Puedes escribirlo con o sin espacios/guiones, el sistema los elimina automáticamente." },
    { titulo: "¿Qué pasa si mi nombre tiene acentos?", contenido: "No hay problema, el sistema acepta letras con acentos y la letra ñ, siempre que no incluyas números ni símbolos." }
];
let opcionesDudas = { abiertoPorDefecto: 0 };
crearAcordeon(contenedorDudas, posiblesDudas, opcionesDudas);
```

El primer parámetro es el id del contenedor donde se va a pintar el acordeón. El segundo es un arreglo de objetos, cada uno con un título y un contenido. El tercero son las opciones: `abiertoPorDefecto` indica qué sección debe iniciar abierta, y `multiple` indica si se permite tener más de una sección abierta al mismo tiempo.

Para comprobar que el componente es reutilizable, en este mismo proyecto se llama otra vez con contenido totalmente distinto:

```javascript
let contenedorPassword = "#acordeonPassword";

let requisitosPassword = [
    { titulo: "Longitud mínima", contenido: "Tu contraseña debe tener al menos 8 caracteres. Ejemplo válido: <code>Melissa1!</code>" },
    { titulo: "Mayúsculas y minúsculas", contenido: "Debe incluir al menos una letra mayúscula y una minúscula. Ejemplo: <code>MeliSSa</code>" },
    { titulo: "Al menos un número", contenido: "Debe contener por lo menos un dígito del 0 al 9. Ejemplo: <code>Melissa1</code>" },
    { titulo: "Carácter especial", contenido: "Debe incluir al menos un símbolo como <code>! @ # $ % &</code>. Ejemplo: <code>Melissa1!</code>" }
];

let opcionesPassword = { multiple: true };

crearAcordeon(contenedorPassword, requisitosPassword, opcionesPassword);
```

Aquí el contenedor y el contenido ya son distintos, y la opción `multiple: true` permite que varias secciones estén abiertas a la vez, a diferencia del primer acordeón donde solo una sección puede estar abierta en un momento dado.

El código completo de la función se encuentra en `js/acordeon.js`, dividido en varias funciones pequeñas: una crea el encabezado, otra crea el panel, otra abre una sección, otra la cierra, y una última decide qué hacer cuando el usuario da clic.

## Capturas de pantalla

Acordeón de dudas de registro con la segunda sección abierta:

![Acordeón de dudas](img/captura_dudas.jpeg)

Acordeón de requisitos de contraseña con varias secciones abiertas al mismo tiempo:

![Acordeón de requisitos de contraseña](img/captura_pass.jpeg)

## Video explicativo

Video mostrando el problema que resuelve el componente, cómo se usa y el resultado en pantalla:

[Ver video](https://youtu.be/NdYFuVgOskg)