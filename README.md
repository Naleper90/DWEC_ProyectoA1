# Práctica Angular - Acceso y manipulación del DOM

## Descripción

Este proyecto es una práctica de 2º DAW (DWEC) para aprender a manipular el DOM con Angular 20+ de forma declarativa y eficiente. Incluye:
- Cambio de color dinámico de un div principal según el navegador.
- Lista dinámica de elementos que se actualiza con un botón.
- Input de texto cuyo valor aparece en tiempo real en pantalla.
- Acceso y modificación de elementos del DOM usando `@ViewChild` y eventos nativos de Angular.

---

## Instrucciones para ejecutar

1. Clona el repositorio:

`git clone https://github.com/Naleper90/DWEC_ProyectoA1`
`cd <dwec-dom-angular>`

2. Instala las dependencias:

`npm install`


3. Arranca la app en modo desarrollo:

`ng serve`


4. Abre [http://localhost:4200](http://localhost:4200) en tu navegador.

---

## Funcionamiento probado

- **Probado en:** macOS (Chrome y Safari).
- **Color dinámico del div principal:** El color cambia automáticamente según el navegador detectado gracias al acceso por `@ViewChild` al elemento y lógica con `navigator.userAgent`.
![div_navegadores](./images/div_navegadores.png)

- **Lista dinámica:** Al pulsar "Añadir ítem" se agrega un nuevo elemento y la vista se actualiza.
- **Input reactivo:** El texto escrito en el input aparece en un `<p>` en tiempo real gracias al binding Angular.
![lista_dinamica](./images/lista_dinamica.png)

---

## Explicación técnica

- **Acceso al DOM:**  
Usamos `@ViewChild` en el componente para obtener una referencia directa al div principal y modificar sus estilos y contenido:
`@ViewChild('content') contentRef!: ElementRef<HTMLDivElement>;`

En el ciclo de vida `ngAfterViewInit`, se aplica el color dependiendo del navegador.
- **Eventos y binding:**  
- Se manejan eventos `(click)` y `(input)` desde el HTML llamando a los métodos definidos en TypeScript.
- Se usa el control de flujo `@for` de Angular 20 para la lista dinámica.
- **Buenas prácticas:**  
- Código atómico y comentado.
- CSS propio en `app.component.css` para los estilos exigidos.

---

## Autor/a

- Natalia Alejo Pérez (2º DAW)

---

## Observaciones

Si pruebas en otros navegadores (como Edge o Firefox) puedes adaptar fácilmente la lógica de detección en el componente.