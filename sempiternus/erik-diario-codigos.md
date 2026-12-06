# Diario de Erik · códigos para Sempiternus

La línea `<style>…</style>` va **al principio de cada mensaje** (portada y cada fragmento),
porque los mensajes de la página 2 del tema no "ven" el estilo del primer mensaje.

> **Caché:** al cambiar este CSS, añade `?v=N` (subiendo el número) al final de la URL del `@import` en los mensajes, o los navegadores seguirán usando la versión vieja hasta 7 días.

## 1. Primer mensaje (portada + índice)

```html
<style>@import url('https://cdn.jsdelivr.net/gh/g4t0eneltejado/recursos-rol@main/sempiternus/erik-diario.css');</style>
<div class="ejh">
<div class="ejh-tapa"><div class="ejh-tapa-goma"></div>
<div class="ejh-tapa-img" style="background-image:url('URL_IMAGEN_300x300');"></div>
<div class="ejh-tapa-titulo">lo que queda</div>
<div class="ejh-tapa-sub">cuaderno de E. J. Hammerstad</div>
<div class="ejh-tapa-aviso">si lo encuentras, devuélvelo. no lo leas.</div>
</div>
<div class="ejh-indice"><div class="ejh-indice-tit">Fragmentos</div><ol>
<li><a href="URL_DEL_MENSAJE">título del fragmento</a><span>fecha incierta</span></li>
<li><a href="URL_DEL_MENSAJE">título del fragmento</a><span>dic. 2026</span></li>
</ol></div>
<div class="ejh-creditos">plantilla por TU_NICK</div>
</div>
```

## 1b. Primer mensaje, versión libreta que se abre (bloc)

Libreta de bolsillo cerrada; al pasar el ratón la tapa gira hacia arriba sobre la espiral
y deja ver la agenda con los fragmentos. En móvil/tablet (sin ratón) se ve ya abierta.

```html
<style>@import url('https://cdn.jsdelivr.net/gh/g4t0eneltejado/recursos-rol@main/sempiternus/erik-diario.css');</style>
<div class="ejh"><div class="ejh-bloc">
<div class="ejh-bloc-espiral"><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span><span></span></div>
<div class="ejh-bloc-agenda">
<div class="ejh-agenda-cab">Fragmentos<span>E. J. H.</span></div>
<ol class="ejh-agenda">
<li><a href="URL_DEL_MENSAJE">título del fragmento</a><span>fecha incierta</span></li>
<li class="tachado"><a href="URL_DEL_MENSAJE">fragmento que ya no cree cierto</a><span>¿?</span></li>
</ol>
<div class="ejh-agenda-pie">no confíes en lo que no esté confirmado.</div>
</div>
<div class="ejh-bloc-tapa"><div class="ejh-tapa-goma"></div>
<div class="ejh-tapa-img" style="background-image:url('URL_IMAGEN_300x300');"></div>
<div class="ejh-tapa-titulo">lo que queda</div>
<div class="ejh-tapa-sub">cuaderno de E. J. Hammerstad</div>
<div class="ejh-tapa-aviso">si lo encuentras, devuélvelo. no lo leas.</div>
<div class="ejh-bloc-pista">pasa el ratón para abrir</div>
</div>
</div>
<div class="ejh-creditos">plantilla por TU_NICK</div>
</div>
```

- La espiral lleva 16 `<span></span>` (una anilla cada uno); no los borres ni los separes en varias líneas.
- Al abrirse, la tapa sube por encima de la libreta y cae por detrás (como un bloc de periodista).
- Cada `<li>` es una línea de la agenda; el número (01, 02…) sale solo.
- `<li class="tachado">` tacha esa entrada a boli rojo.
- Si hay más de ~15 fragmentos, la agenda hace scroll por dentro.
- La frase de abajo (`ejh-agenda-pie`) y la pista de la tapa (`ejh-bloc-pista`) se pueden cambiar o borrar.

## 2. Cada recuerdo (una respuesta por fragmento)

```html
<style>@import url('https://cdn.jsdelivr.net/gh/g4t0eneltejado/recursos-rol@main/sempiternus/erik-diario.css');</style>
<div class="ejh"><div class="ejh-hoja">
<div class="ejh-cab"><div class="ejh-num">07</div><div class="ejh-titulo">título del recuerdo</div>
<div class="ejh-datos"><span>Fecha · <b>¿2019?</b></span><span>Lugar · <b>Lisboa</b></span><span>Certeza · <span class="ejh-certeza c2"></span></span></div></div>
<div class="ejh-texto">Texto del recuerdo. Puedes usar <span class="ejh-tachon">palabras tapadas</span> que se leen al pasar el ratón, o <span class="ejh-raya">tachar algo</span> que ya no crees cierto.

Los saltos de línea normales funcionan como párrafos (no dejes uno justo después de abrir ni antes de cerrar este div).</div>
<div class="ejh-margen">nota escrita más tarde, al margen</div>
<div class="ejh-pie"><span class="ejh-sello">sin verificar</span></div>
</div></div>
```

### Piezas opcionales
- **Certeza**: cambia `c2` por `c0` … `c5` (de ○○○○○ a ●●●●●).
- **Sello**: `ejh-sello` (rojo) · `ejh-sello ok` (verde, p. ej. "confirmado") · `ejh-sello duda` (ocre, p. ej. "¿falso?"). El texto lo eliges tú.
- **Nota al margen** y **sello**: bórralos si no los quieres en ese fragmento.
- **Tachones**: `<span class="ejh-tachon">…</span>` (tapado, se lee al pasar el ratón) · `<span class="ejh-raya">…</span>` (tachado a boli).
