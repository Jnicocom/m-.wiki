**m-** es una librería CSS/JS creada por [Jnico](https://twitter.com/Jnicocom "Jnico's Twitter") que facilita la maquetación de contenidos para la web de Movistar Colombia. :punch:

&nbsp;

> **Asegúrate de conocer esto [antes de empezar](#antes-de-empezar "Antes de empezar")**.

# ¿Qué necesitas crear?

- [x] [Botón](https://github.com/Jnicocom/m-/wiki/Bot%C3%B3n "Botón")
- [x] [Carrusel](https://github.com/Jnicocom/m-/wiki/Carrusel "Carrusel")
- [x] [Tab](https://github.com/Jnicocom/m-/wiki/Tab "Tab")
- [x] Modal (próximamente)
- [x] Acordión (próximamente)
- [x] Descubre API (próximamente)

## También tienes a la mano...

- [x] [Colores](https://github.com/Jnicocom/m-/wiki/Colores "Colores")

&nbsp;
***

# Antes de empezar

## Instalación para trabajo en local

1. Incluye las siguientes líneas antes de la etiqueta `</head>`:

>HTML

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/slick-carousel/1.9.0/slick.css">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/slick-carousel/1.9.0/slick-theme.css">
<link rel="stylesheet" href="https://descubre.movistar.co/m-/1.0.0.css">
<script src="https://code.jquery.com/jquery-2.2.4.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/slick-carousel/1.9.0/slick.js"></script>
```

2. Después, incluye la siguiente línea justo antes de la etiqueta `</body>`:

>HTML

```html
<script href="https://descubre.movistar.co/m-/1.0.0.js">
```

&nbsp;

## Instalación para trabajo en LifeRay

(próximamente)

&nbsp;

## Como usar m-

Para usar m- solo necesitas clases CSS que definen **objetos** y **modificadores**; algunos requieren atributos adicionales que irás conociendo en esta cómoda aventura.

1. **Usa un objeto** para crear la base:

> HTML

```html
<div class="m-objeto">
    <!-- ... -->
</div>
```

2. Luego, **añade uno o varios modificadores** para *modificar* sus características:

> HTML

```html
<div class="m-objeto m--modificador">
    <!-- ... -->
</div>
```

&nbsp;
***

# Cosas que no sobra saber

* Los objetos siempre inician con `m-` mientras que los modificadores con `m--`.
* Los modificadores no deben ser usados sin primero definir su objeto.