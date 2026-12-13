# Józef "Mike" Rutkowski · plantilla de post

Plantilla para el foro **Don't think twice**: estilo neo negro tipo *Drive*, con cabecera de cine, taxímetro con los datos del tema y radio de la centralita. Se adapta al modo claro y oscuro del foro (usa sus variables oficiales).

CSS: `dtt/jozef-taxi.css`

---

## Plantilla completa

Copia esto en el post. Cambia lo que va en MAYÚSCULAS.

```html
<style>@import url('https://cdn.jsdelivr.net/gh/g4t0eneltejado/recursos-rol@main/dtt/jozef-taxi.css');</style>
<div class="jzf"><div class="jzf-film" style="background-image:url('URL_DE_LA_IMAGEN');"><span class="jzf-name">Mike Rutkowski</span></div><div class="jzf-meter"><div><b>Tarifa</b> FECHA</div><div><b>Hora</b> HORA</div><div><b>Origen</b> LUGAR</div><div><b>Pasajero</b> PERSONAJE</div></div><div class="jzf-body">

TEXTO DEL POST AQUÍ.

</div><div class="jzf-credits"><span>Unit 47 · Sydney NSW</span><span>con: PERSONAJE</span></div></div>
```

**Imagen de cabecera:** horizontal, mínimo 560×170 px. Queda mejor oscura y nocturna (luces de ciudad, interior del coche…).

**Taxímetro:** Tarifa = fecha del rol, Hora = hora en el rol, Origen = lugar, Pasajero = con quién rolea. Puedes cambiar las etiquetas (por ejemplo, *Destino* en vez de *Origen*).

**Créditos:** la parte de la izquierda es la "licencia" del taxi; la derecha, con quién rolea. Admite enlace: `con: <a href="LINK">Nombre</a>`.

---

## Códigos para dentro del texto

Diálogo de Mike (rosa neón):

```html
<span class="jzf-say">"Diálogo."</span>
```

Pensamientos:

```html
<span class="jzf-think">Pensamiento.</span>
```

Diálogo de otro personaje (color de acento del foro):

```html
<span class="jzf-other">"Diálogo."</span>
```

Radio de la centralita (con un piloto ámbar que parpadea):

```html
<div class="jzf-radio"><b>DISPATCH ·</b> Unidad 47, recogida en Oxford Street esquina con Crown. ¿Me copias?</div>
```

---

## Notas

Si el foro sigue mostrando la versión antigua después de editar el CSS, purga la caché visitando: `https://purge.jsdelivr.net/gh/g4t0eneltejado/recursos-rol@main/dtt/jozef-taxi.css`

El rosa y el ámbar se mezclan con el color de texto del foro, así que en modo claro salen algo más oscuros para que se lean bien.
