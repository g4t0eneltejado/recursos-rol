# Józef "Mike" Rutkowski · plantilla de post

Plantilla para el foro **Don't think twice**: créditos de apertura estilo *Drive*, con atardecer neón, el nombre en rosa y los datos del tema en una línea de taxímetro. Siempre oscura, esté el foro en modo claro u oscuro.

CSS: `dtt/jozef-taxi.css`

---

## Plantilla completa

Copia esto en el post. Cambia lo que va en MAYÚSCULAS. Va todo en una línea a propósito: el foro convierte los saltos de línea del código en huecos en blanco.

```html
<style>@import url('https://fonts.googleapis.com/css2?family=Mr+Dafoe&family=Share+Tech+Mono&family=Cormorant+Garamond:ital,wght@0,500;1,500&display=swap');@import url('https://cdn.jsdelivr.net/gh/g4t0eneltejado/recursos-rol@main/dtt/jozef-taxi.css');</style><div class="jzf"><div class="jzf-film"><span class="jzf-name">Mike Rutkowski</span></div><div class="jzf-meter"><span>FECHA</span><span>HORA</span><span>LUGAR</span><span>con PERSONAJE</span></div><div class="jzf-body">TEXTO DEL POST AQUÍ.</div><div class="jzf-credits">— Unit 47 —</div></div>
```

**Cabecera:** sin imagen sale un atardecer neón de morado a rosa. Para poner foto, cambia `<div class="jzf-film">` por:

```html
<div class="jzf-film" style="background-image:url('URL_DE_LA_IMAGEN');">
```

La foto se ve con un filtro de atardecer por encima. Queda mejor horizontal (mínimo 560×180 px) y nocturna.

**Taxímetro:** cada `<span>` es un dato y los puntos ámbar se ponen solos. Puedes quitar o añadir datos.

**Texto:** dentro del texto sí puedes usar saltos de línea normales para separar párrafos.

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

Diálogo de otro personaje (ámbar suave):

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

Las fuentes (Mr Dafoe, Share Tech Mono y Cormorant Garamond) se cargan desde la primera línea del código del post. Si las quitas, el nombre sale en otra letra.
