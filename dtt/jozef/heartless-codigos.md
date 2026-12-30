# Heartless · firma de Józef "Mike" Rutkowski

Firma para el foro **Don't think twice**: la calle de noche vista desde el taxi, título en neón que se funde (*Heartless* → *Heart*), cuatro ventanas con gifs y dos frases en bloque. Mide 600×260, como la de Poppy, y encoge entera en pantallas estrechas.

CSS: [`heartless.css`](heartless.css), cargado desde jsDelivr con la versión fijada al commit `8b0bde9`.

## Código

Se pega tal cual en la firma del perfil, en una sola línea para que el foro no meta saltos.

```html
<style>@import url('https://cdn.jsdelivr.net/gh/g4t0eneltejado/recursos-rol@8b0bde9/dtt/jozef/heartless.css');</style><div class="jzh"><div class="bg"><img src="https://i.pinimg.com/originals/c9/05/10/c905108be3044ce04b650a995faaf475.gif" alt=""></div><div class="az"></div><div class="so"></div><div class="ha"></div><div class="rf">Heart<i>less</i></div><div class="ti">Heart<i>less</i></div><div class="su">but great at driving</div><div class="g g1"><img src="https://64.media.tumblr.com/7a884adf37bb3dd18dd802236457cc4e/cdbedbf20dbaeea0-4e/s540x810/27fafae726fc4da833b36a47064d01425d57aacd.gif" alt=""></div><div class="g g2"><img src="https://i.ibb.co/pBg1VxVm/cb0c799ae70b945b90868e5fd9217071-1.gif" alt=""></div><div class="t1"><span style="font-size:6.452cqw">TOXIC,</span><span style="font-size:3.296cqw">BUT ALWAYS</span><span style="font-size:5.029cqw">ON TIME</span></div><div class="g g3"><img src="https://i.pinimg.com/originals/83/43/64/834364ef99a304bc4724b6d09cc79f66.gif" alt=""></div><div class="t2"><span style="font-size:3.625cqw;letter-spacing:0.491cqw">HIGHWAY</span><span style="font-size:3.625cqw;letter-spacing:0.445cqw">TO HELL.</span><span style="font-size:3.625cqw;letter-spacing:0.068cqw">TOLLS NOT</span><span style="font-size:3.625cqw;letter-spacing:0.234cqw">INCLUDED</span></div><div class="g g4"><img src="https://i.ibb.co/KjVmSmSJ/dc839a2ade177b79dc5ad293ce1b5e4a-1-1.gif" alt=""></div></div>
```

## Qué se puede cambiar

- **Título:** sale dos veces (`rf` es el reflejo en la carretera y `ti` el neón). Lo que va dentro de `<i>` es lo que se funde.
- **Subtítulo:** en `su`.
- **Frases:** en `t1` (izquierda) y `t2` (derecha). Cada línea lleva su `font-size` y `letter-spacing` calculados para llenar el ancho justo, así que al cambiar el texto hay que recalcularlos.
- **Gifs:** `bg` es el fondo, `g1` arriba izquierda, `g2` abajo izquierda, `g3` arriba derecha y `g4` abajo derecha. Se viran solos a la gama gris (`#64868f` en `.az` y `.g::after`). El encuadre de cada uno es su `object-position` en el CSS.
- **Color del neón:** `--c` en `.jzh`, ahora `#b4c9ce`.
- **Línea del borde:** `.jzh::after`, ahora `#4c5759`.

Si se cambia el CSS, hay que poner el commit nuevo en el enlace del código.

## Versión azul

La primera versión, en azul neón, sigue en el commit `64e11e5`: basta con poner ese commit en el enlace del código.
