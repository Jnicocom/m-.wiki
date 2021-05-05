Usa la siguiente estructura para crear un botón:

> HTML

```html
<a class="m-button" href="#" data-layer-copy="Copy del botón">
    Copy del botón
</a>
```

###### Un botón se compone de los siguientes elementos:

| Elemento |
| :------------ |
| [m-button](#m-button "m-button") |

&nbsp;
***

# m-button

**&rsaquo; `m-button`** crea un botón.

* Debes crearlo usando la etiqueta `<a>`.

* Debes asignarle el atributo `data-layer-copy` con el copy del botón.

* Puedes usar `<br>` para crear un salto de línea.


###### El elemento m-button soporta los siguientes modificadores:

| Modificador | Colocación |
| :------------ | :------------ |
| [m--template](#m--template "m--template") | 1 |
| [m--icon](#m--icon "m--icon") | 2 |
| [m--icon-position](#m--icon-position "m--icon-position") | 3 |
| [m--active](#m--active "m--active") | 4 |

&nbsp;

## m--template

**&rsaquo; `m--template-blue-dark`** _(por defecto)_ modifica el fondo del botón a **azul oscuro con texto blanco**.

**&rsaquo; `m--template-blue-dark-2`** modifica el fondo del botón a **azul claro con texto y borde blanco**.

**&rsaquo; `m--template-blue-light`** modifica el fondo del botón a **azul claro con texto blanco**.

**&rsaquo; `m--template-blue-light-2`** modifica el fondo del botón a **azul claro con texto y borde blanco**.

**&rsaquo; `m--template-green-light`** modifica el fondo del botón a **verde claro con texto blanco**.

**&rsaquo; `m--template-green-light-2`** modifica el fondo del botón a **verde claro con texto y borde blanco**.

**&rsaquo; `m--template-white`** modifica el fondo del botón a **blanco con texto azul oscuro**.

**&rsaquo; `m--template-white-2`** modifica el fondo del botón a **blanco con texto y borde azul oscuro**.

**&rsaquo; `m--template-white-3`** modifica el fondo del botón a **blanco con texto y borde azul claro**.

&nbsp;

## m--icon

**&rsaquo; `m--icon-call-center`** añade el ícono "call center" al botón.

**&rsaquo; `m--icon-phone`** añade el ícono "phone" al botón.

&nbsp;

## m--icon-position

**&rsaquo; `m--icon-position-right`** desplaza el ícono hacia la derecha del botón.

&nbsp;

## m--active

**&rsaquo; `m--active`** modifica el estado del botón a "activo".

* Útil para [mostrar un tab por defecto](https://github.com/Jnicocom/m-/wiki/Tab#mostrar-un-tab-por-defecto "mostrar un tab por defecto").

&nbsp;