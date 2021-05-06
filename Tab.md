Usa la siguiente estructura para crear un tab doble:

> HTML

```html
<div class="m-tab m--template-buttons">
    <a class="m-button" data-layer-copy="Botón tab 1" data-show-tab-id="tab-1">Botón tab 1</a>
    <a class="m-button" data-layer-copy="Botón tab 2" data-show-tab-id="tab-2">Botón tab 2</a>
</div>

<div class="m-tab" id="tab-1">
    Contenido del tab 1
<div>

<div class="m-tab" id="tab-2">
    Contenido del tab 2
<div>
```

###### Un tab se compone de los siguientes elementos:

| Elemento |
| :------------ |
| [m-tab](#m-tab "m-tab") |

&nbsp;
***

# m-tab

**&rsaquo; `m-button`** crea un tab.

* Debe asignarse el atributo `id` con un nombre único.

###### El elemento m-tab soporta los siguientes modificadores:

| Modificador | Colocación |
| :------------ | :------------ |
| [m--template](#m--template "m--template") | 1 |

&nbsp;

## m--template

**&rsaquo; `m--template-buttons`** modifica el tab para la inclusión exclusiva de botones.

* Debe eliminarse el atributo `id` de este `m-tab`.

* Debe contener únicamente `m-button` y asignarles el atributo `data-show-tab-id` con el `id` del `m-tab` que mostrará al ser pulsado.

&nbsp;
***

# Cosas que no sobra saber

&nbsp;

## Mostrar un tab por defecto

Usa el modificador `m--active` en el `m-button` al que corresponde el `m-tab` que deseas mostrar por defecto.

> Por ejemplo, mostrar el **tab 2** por defecto:

```html
<div class="m-tab m--template-buttons">
    <a class="m-button" data-layer-copy="Botón tab 1" data-show-tab-id="tab-1">Botón tab 1</a>
    <a class="m-button m--active" data-layer-copy="Botón tab 2" data-show-tab-id="tab-2">Botón tab 2</a>
</div>
```
