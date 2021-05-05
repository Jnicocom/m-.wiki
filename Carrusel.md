Usa la siguiente estructura para crear un carrusel e incluir un slide:

> HTML

```html
<div class="m-carousel">
    <div class="m-carousel__slide">
        <div class="m-carousel__block m--hero">
            <div class="m-carousel__text">
                Copy secundario del slide
            </div>
            <div class="m-carousel__text">
                Copy primario del slide; usa br <br>
                para añadir saltos de línea
            </div>
        </div>
        <div class="m-carousel__block">
            <img class="m-carousel__bullet" src="" alt="">
        </div>
        <div class="m-carousel__block">
            <div class="m-carousel__block m--buttons" data-category="movistarco - home - carrusel">
                <a class="m-button" href="#" data-layer-copy="Texto del botón">Texto del botón</a>
            </div>
            <span class="m-carousel__text m--smaller">
                Aplican términos y condiciones
            </span>
        </div>
    </div>
</div>
```

###### Un carrusel se compone de los siguientes elementos:

| Elemento |
| :------------ |
| [m-carousel](#m-carousel "m-carousel") |
| [m-carousel__slide](#m-carousel__slide "m-carousel__slide") |
| [m-carousel__block](#m-carousel__block "m-carousel__block") |
| [m-carousel__text](#m-carousel__text "m-carousel__text") |
| [m-carousel__bullet](#m-carousel__bullet "m-carousel__bullet") |
| [m-carousel__callback](#m-carousel__callback "m-carousel__callback") |

&nbsp;

------------

# m-carousel

**&rsaquo; `m-carousel`** crea un carrusel.

* Debe contener exclusivamente `m-carousel__slide`.

###### El elemento m-carousel soporta los siguientes modificadores:

| Modificador | Colocación |
| :------------ | :------------ |
| [m--template](#m--template "m--template") | 1 |
| [m--size](#m--size "m--size") | 2 |
| [m--debug](#m--debug "m--debug") | 3 |

&nbsp;

## m--template

**&rsaquo; `m--template-custom-slick`** habilita la creación de un slick personalizado.

> Por ejemplo, reemplazar el slick por defecto del carrusel **--easy-carousel**:

> HTML
```html
<div class="m-carousel m--template-custom-slick --easy-carousel">
    <!-- m-carousel__slider -->
</div>
```
> JS
```js
$('.--easy-carousel').slick({
    //...
});
```

&nbsp;

## m--size

**&rsaquo; `m--size-small`** reduce la altura del carrusel y ajusta sus elementos.

&nbsp;

## m--debug

**&rsaquo; `m--debug`** habilita el modo debug.

&nbsp;

------------

# m-carousel__slide

**&rsaquo; `m-carousel__slide`** crea un slide.

* Debe crearse como hijo inmediado de un `m-carousel`.

> **Nota:** El modificador personalizado de cada `m-carousel__slide` posee un wrap de forma automática.

> Por ejemplo, el wrap generado de forma automática del slide **--easy-banner-slide** será:

> HTML

```html
<div class="m-carousel__slide-wrap --easy-banner-slide-wrap"> <!-- wrap automático -->
    <div class="m-carousel__slide --easy-banner-slide">
        <!-- m-carousel__block -->
    </div>
</div>
```
&nbsp;

------------

# m-carousel__block

**&rsaquo; `m-carousel__block`** crea un bloque.

* La primera instancia debe crearse como hijo inmediado de un `m-carousel__slide`.
* Puede contener otros `m-carousel__block`.

###### El elemento m-carousel__block soporta los siguientes modificadores:

| Modificador | Colocación |
| :------------ | :------------ |
| [m--template](#m--template "m--template") | 1 |

&nbsp;

## m--template

**&rsaquo; `m--template-hero`** modifica el bloque para la inclusión exclusiva de copys primarios y secundarios.

* Debe contener únicamente `m-carousel__text` hasta un máximo de dos.

> **Nota:** Si existe un único `m-carousel__text` este será el copy primario.

> HTML

```html
<div class="m-carousel__block m--hero">
    <div class="m-carousel__text">
        Copy primario
    </div>
</div>
```

> **Nota:** Si existen dos `m-carousel__text` el primero será el copy secundario y el segundo el primario.

> HTML

```html
<div class="m-carousel__block m--hero">
    <div class="m-carousel__text">
        Copy secundario
    </div>
    <div class="m-carousel__text">
        Copy primario
    </div>
</div>
```

**&rsaquo; `m--template-buttons`** modifica el bloque para la inclusión exclusiva de botones.

* Debe contener únicamente `m-button` hasta un máximo de dos.

&nbsp;

------------

# m-carousel__text

**&rsaquo; `m-carousel__text`** crea un texto.

###### El elemento m-carousel__text soporta los siguientes modificadores:

| Modificador | Colocación |
| :------------ | :------------ |
| [m--size](#m--size "m--size") | 1 |
| [m--weight](#m--weight "m--weight")| 2 |
| [m--color](#m--color "m--color") | 3 |
| [m--align](#m--align "m--align") | 4 |

&nbsp;

## m--size

**&rsaquo; `m--size-smaller`** reduce el tamaño del texto al máximo.

**&rsaquo; `m--size-small`** reduce el tamaño del texto.

**&rsaquo; `m--size-medium`** aumenta el tamaño del texto.

**&rsaquo; `m--size-large`** aumenta el tamaño del texto.

**&rsaquo; `m--size-larger`** aumenta el tamaño del texto al máximo.

&nbsp;

## m--weight

**&rsaquo; `m--weight-lighter`** reduce el peso del texto al máximo.

**&rsaquo; `m--weight-normal`** aumenta el peso del texto.

**&rsaquo; `m--weight-bold`** aumenta el peso del texto al máximo.

&nbsp;

## m--color

**&rsaquo; `m--color-blue`** modifica el color del texto a azul claro.

**&rsaquo; `m--color-blue-2`** modifica el color del texto a azul oscuro.

**&rsaquo; `m--color-gray`** modifica el color del texto a gris oscuro.

&nbsp;

## m--align

**&rsaquo; `m--align-right`** alinea el texto a la derecha.

**&rsaquo; `m--align-left`** alinea el texto a la izquierda.

&nbsp;

------------

# m-carousel__bullet

**&rsaquo; `m-carousel__bullet`** crea un bullet.

* Debe crearse usando la etiqueta `<img>`.

| Modificador | Colocación |
| :------------ | :------------ |
| [m--size](#m--size "m--size") | 1 |
| [m--position](#m--position "m--position") | 2 |

&nbsp;

## m--size

**&rsaquo; `m--size-medium`** aumenta el tamaño de la imagen.

&nbsp;

## m--position

**&rsaquo; `m--position-end`** desplaza la imagen hacia la derecha.

**&rsaquo; `m--position-start`** desplaza la imagen hacia la izquierda.

&nbsp;

------------

# m-carousel__callback

**&rsaquo; `m-carousel__callback`** crea un callback.

* Debe crearse usando la etiqueta `<iframe>`.

&nbsp;
***

# Preguntas frecuentes

## Parámetros por defecto del slick de un carrusel

```js
//JS

slick({
    autoplay: true,
    autoplaySpeed: 7000,
    speed: 500,
    arrows: false,
    infinite: true,
    dots: true,
    nextArrow: '<div class="m-carousel__arrow m--next"><span class="m-carousel__arrow__icon"></span><span class="m-carousel__arrow__icon m--white"></span></div>',
    prevArrow: '<div class="m-carousel__arrow m--previous"><span class="m-carousel__arrow__icon"></span><span class="m-carousel__arrow__icon m--white"></span></div>',
    mobileFirst: true,
    responsive: [
        {
            breakpoint: 767,
            settings: {
                arrows: true
            }
        }
    ]
});
```