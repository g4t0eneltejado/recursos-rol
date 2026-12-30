# Józef "Mike" Rutkowski · plantilla de post

Plantilla para el foro **Don't think twice**: créditos de apertura estilo *Drive*, con imagen de cabecera, título en neón, datos del tema en línea de taxímetro y mensajes de radiotaxi. Siempre oscura.

CSS: [`dtt/jozef/jz.css`](jz.css), cargado desde jsDelivr con la versión fijada al commit `4372922` (así nunca sirve copias viejas de caché).

---

## Plantilla

```html
<style>@import url('https://cdn.jsdelivr.net/gh/g4t0eneltejado/recursos-rol@4372922/dtt/jozef/jz.css');</style><div class="jz"><div class="jz-h" style="background-image:url('https://yourimageshare.com/ib/BcMJxwRRvm.png')">Night Crawler</div><div class="jz-m">FECHA / HORA / LUGAR / con PERSONAJE</div><div class="jz-t">TEXTO DEL POST AQUÍ.

[b]—Diálogo.[/b]</div></div>
```

## Radio

Se pega dentro del texto del post:

```html
<div class="jz-r">Unidad 47, recogida en Oxford Street esquina con Crown. ¿Me copias?</div>
```

---

## Cómo usarla

**Título:** va directamente dentro de `<div class="jz-h" ...>`. Para frases largas, usa `class="jz-h l"`: el título baja a 34 px, se reparte en dos líneas y brilla menos.

**Diálogos:** `[b]...[/b]`. Salen en el color del grupo con un brillo suave.

**Color:** se pone solo con el color del grupo de quien publica (lo lee de la clase del grupo que el foro pone en cada mensaje: Locals, Arts and Sports, etc.). En la vista previa, donde no hay grupo, sale `#7DAFB8` (Locals). Si quieres forzar otro color, añádelo así: `<div class="jz" style="--c:#XXXXXX">`.

**Radio:** la etiqueta *DISPATCH* se pone sola y el borde parpadea. Pégala sin saltos de línea justo antes ni justo después para que no deje huecos.

**Texto:** se puede escribir con saltos de línea normales entre párrafos. Lo que va pegado son las etiquetas del principio y del final.

**Cabecera:** para cambiar la imagen, sustituye la URL dentro de `background-image:url('...')`.

**Créditos:** `code by g4t0` sale solo al final.

---

## Si cambias el CSS

Edita `dtt/jozef/jz.css` y copia el hash corto del nuevo commit (los 7 primeros caracteres). Cambia `@4372922` por ese hash en la línea del `@import`. Los posts antiguos seguirán con la versión anterior hasta que les cambies el hash.

Hasta diciembre de 2026 este CSS estaba en `dtt/`. Los posts con un commit anterior a `4372922` usan la ruta vieja y siguen funcionando: si les cambias el commit, cambia también la ruta a `dtt/jozef/`.
