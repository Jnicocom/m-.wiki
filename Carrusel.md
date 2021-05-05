Usa la siguiente estructura para crear un carrusel e incluir un slide:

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

| Elemento | Clase |
| :------------ | :------------ |
| [Carousel](#carousel "Carousel") | m-carousel |
| [Slide](#slide-carousel "Slide") | m-carousel__slide |
| [Block](#block-carousel "Block") | m-carousel__block |
| [Text](#text-carousel "Text") | m-carousel__text |
| [Bullet](#bullet-carousel "Bullet") | m-carousel__bullet |
| [Callback](#callback-carousel "Callback") | m-carousel__callback |

------------

# m-carousel

**&rsaquo; `m-carousel`** crea un carrusel.

* Debe contener exclusivamente `m-carousel__slide`.

###### El elemento m-carousel soporta los siguientes modificadores:

| Modificador | Clase |
| :------------ | :------------ |
| [Template](#template "Template") | m--template |
| [Size](#size "Size") | m--size |
| [Debug](#debug "Debug") | m--debug |

------------

## m--template

**&rsaquo; `m--template-custom-slick`** habilita la creación de un slick personalizado, por ejemplo:

```html
<div class="m-carousel m--template-custom-slick --mi-carrusel">
    <!-- m-carousel__slider -->
</div>

<script>
    $('.--mi-carrusel').slick({
        //...
    });
</script>
```

## m--size

**&rsaquo; `m--size-small`** reduce la altura del carrusel y ajusta sus elementos.

## m--debug

**&rsaquo; `m--debug`** habilita el modo debug.

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

# m-carousel__slide

**&rsaquo; `m-carousel__slide`** crea un slide.

* <ins>Debe</ins> crearse como hijo inmediado de un `m-carousel`.

> Cada `m-carousel__slide` y su modificador personalizado posee un wrap de forma automática, por ejemplo:

```html
<div class="m-carousel__slide-wrap --mi-modificador-personalizado-wrap"> <!-- wraps automåticos -->
    <div class="m-carousel__slide --mi-modificador-personalizado">
        <!-- m-carousel__block -->
    </div>
</div>
```

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

# m-carousel__block

**&rsaquo; `m-carousel__block`** crea un bloque.

* <ins>La primera instancia debe</ins> crearse como hijo inmediado de un `m-carousel__slide`.
* Puede contener otros `m-carousel__block`.

## m--template

**&rsaquo; `m--hero`** modifica el bloque para la inclusión exclusiva de copys primarios y secundarios.

* <ins>Debe</ins> contener únicamente `m-carousel__text` hasta un máximo de dos.

> Si existe un único `m-carousel__text` este será el copy primario.

```html
<div class="m-carousel__block m--hero">
    <div class="m-carousel__text">
        Copy primario
    </div>
</div>
```

> Si existen dos `m-carousel__text` el primero será el copy secundario y el segundo el primario.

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

**&rsaquo; `m--buttons`** modifica el bloque para la inclusión exclusiva de botones.

* <ins>Debe</ins> contener únicamente `m-button` hasta un máximo de dos.

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

# m-carousel__text

**&rsaquo; `m-carousel__text`** crea un texto.

------------

## m--color

**&rsaquo; `m--color-blue`** modifica el color del texto a azul claro.

**&rsaquo; `m--color-blue-2`** modifica el color del texto a azul oscuro.

**&rsaquo; `m--color-gray`** modifica el color del texto a gris oscuro.

## m--size

**&rsaquo; `m--size-smaller`** reduce el tamaño del texto al máximo.

**&rsaquo; `m--size-small`** reduce el tamaño del texto.

**&rsaquo; `m--size-medium`** aumenta el tamaño del texto.

**&rsaquo; `m--size-large`** aumenta el tamaño del texto.

**&rsaquo; `m--size-larger`** aumenta el tamaño del texto al máximo.

## m--weight

**&rsaquo; `m--weight-lighter`** reduce el peso del texto al máximo.

**&rsaquo; `m--weight-normal`** aumenta el peso del texto.

**&rsaquo; `m--weight-bold`** aumenta el peso del texto al máximo.

## m--align

**&rsaquo; `m--align-right`** alinea el texto a la derecha.

**&rsaquo; `m--align-left`** alinea el texto a la izquierda.

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

# m-carousel__bullet

**&rsaquo; `m-carousel__bullet`** crea un bullet.

* <ins>Debe</ins> crearse usando la etiqueta `<img>`.

------------

## m--size

**&rsaquo; `m--medium`** aumenta el tamaño de la imagen.

## m--position

**&rsaquo; `m--end`** desplaza la imagen hacia la derecha.

**&rsaquo; `m--start`** desplaza la imagen hacia la izquierda.

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

# m-carousel__callback

**&rsaquo; `m-carousel__callback`** crea un callback.

* <ins>Debe</ins> crearse usando la etiqueta `<iframe>`.