# Examen práctico de HTML y CSS

Antes de la entrevista, descarga y extrae este repositorio. Abre la carpeta completa en tu editor y abre cada `index.html` en el navegador. Puedes trabajar sin conexión y sin instalar dependencias. Cada carpeta tiene una maqueta y su hoja `styles.css`.

## Componentes

- [Formulario de acceso](./01-formulario-acceso/index.html)
- [Tarjeta de estudiante](./02-tarjeta-estudiante/index.html)
- [Grupo de botones](./03-grupo-botones/index.html)
- [Barra de navegación](./04-barra-navegacion/index.html)
- [Menú lateral](./05-menu-lateral/index.html)
- [Tarjeta de aviso](./06-tarjeta-aviso/index.html)
- [Tarjeta de producto](./07-tarjeta-producto/index.html)
- [Formulario de registro](./08-formulario-registro/index.html)
- [Barra de búsqueda](./09-barra-busqueda/index.html)
- [Lista de enlaces con iconos](./10-lista-enlaces/index.html)
- [Galería de imágenes](./11-galeria-imagenes/index.html)
- [Pie de página](./12-pie-pagina/index.html)

## Entrevista de 10 minutos

El docente elegirá una carpeta y te indicará qué cambiar en el HTML, cómo redistribuir los elementos con Flexbox y qué ajuste de estilo aplicar. Al terminar, guarda los archivos, recarga el navegador para comprobar que el componente funciona y explica qué cambiaste en el HTML y el CSS, qué contenedor y propiedades de Flexbox modificaste y por qué.

Para prepararte, identifica en cada ejercicio el contenedor flexible y sus elementos directos. Prueba cambios en la dirección, la alineación, la distribución del espacio y la separación. También puedes practicar con colores, tipografía, bordes, espacio interior y `:hover`.

## Ejemplo de examen

### 08 · Formulario de registro

La imagen muestra cómo se ve el formulario antes de los cambios.

![Formulario Registro al taller con los campos Nombre y Correo y el botón Registrarme](./08-formulario-registro/captura.png)

Abre la carpeta `08-formulario-registro` y realiza estos cambios durante la entrevista.

1. **HTML.** Agrega un campo de teléfono después del correo, dentro de `.contacto`. Asocia la etiqueta «Teléfono» a su campo de tipo `tel`.
2. **Flexbox.** Coloca el correo y el teléfono uno debajo del otro con 12 píxeles de separación.
3. **CSS.** Cambia el fondo y el borde del botón «Registrarme» a azul oscuro y conserva el texto blanco.
4. **Funcionamiento.** Guarda los archivos, recarga el navegador y comprueba que puedes escribir en los tres campos y que los cambios se ven como se pidió.
5. **Explicación.** Explica cómo vinculaste la etiqueta con el campo nuevo, por qué los cambios de Flexbox colocan los campos en columna y qué regla controla el aspecto del botón.

## Evaluación

| Criterio | Puntos |
| --- | ---: |
| Explicación de los cambios | 3 |
| Flexbox | 2 |
| Estructura HTML | 2 |
| Estilos CSS | 2 |
| Funcionamiento en el navegador | 1 |
| **Total** | **10** |

Los iconos son de [Ionicons 7.4.0](https://github.com/ionic-team/ionicons/tree/v7.4.0/src/svg). Están incluidos en una [hoja de estilos local](./recursos/ionicons/iconos.css) y usan la propiedad `color`. Consulta su [licencia MIT](./recursos/ionicons/LICENSE).
# examen-html
