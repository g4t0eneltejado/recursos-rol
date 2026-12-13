# Józef "Mike" Rutkowski · plantilla de post

Plantilla única para el foro **Don't think twice**: créditos de apertura estilo *Drive*, con GIF de cabecera, nombre en neón, datos del tema en línea de taxímetro y mensajes de radiotaxi. Siempre oscura y con el CSS dentro (no depende de ningún archivo externo).

---

## Plantilla

```html
<style>@import url('https://fonts.googleapis.com/css2?family=Mr+Dafoe&family=Share+Tech+Mono&family=Cormorant+Garamond:wght@500;700&display=swap');.jz{--c:#7DAFB8;max-width:560px;margin:auto;padding-bottom:14px;background:#141218!important;color:#cfc9d6!important;font:500 16px/1.7 'Cormorant Garamond',serif!important;text-align:justify}.jz-h{height:190px;display:flex;align-items:center;justify-content:center;background:center/cover;box-shadow:inset 0 -70px 50px #141218,inset 0 50px 40px #0008}.jz-h span{font:58px 'Mr Dafoe',cursive;color:var(--c);text-shadow:0 0 6px var(--c),0 0 30px var(--c)}.jz-m,.jz-c{text-align:center;font:11px 'Share Tech Mono',monospace;letter-spacing:3px;text-transform:uppercase;color:#8d8599}.jz-m{padding:12px 0 20px}.jz-t{padding:0 32px}.jz b,.jz strong{color:var(--c);text-shadow:0 0 6px var(--c)}.jz-r{margin:10px 0;padding:8px 12px;border-left:2px solid var(--c);background:#1b1821;font:12px/1.5 'Share Tech Mono',monospace;text-align:left;animation:jzr 1.4s steps(2,start) infinite}.jz-r:before{content:'DISPATCH · ';color:var(--c)}@keyframes jzr{to{border-color:transparent}}.jz-c{margin-top:22px;font-size:8px;text-transform:none;color:#4a4553}</style><div class="jz"><div class="jz-h" style="background-image:url('https://i.pinimg.com/originals/31/96/13/319613636fa3914013b45390ff505bcc.gif')"><span>Mike Rutkowski</span></div><div class="jz-m">FECHA / HORA / LUGAR / con PERSONAJE</div><div class="jz-t">TEXTO DEL POST AQUÍ.

[b]—Diálogo.[/b]<div class="jz-r">Unidad 47, recogida en Oxford Street esquina con Crown. ¿Me copias?</div>Más texto.</div><div class="jz-c">code by g4t0</div></div>
```

---

## Cómo usarla

**Diálogos:** `[b]...[/b]`. Salen en neón con el color del grupo.

**Radiotaxi:** `<div class="jz-r">Mensaje.</div>`. La etiqueta *DISPATCH* se pone sola y el borde parpadea como el piloto de la emisora. Pégalo al texto de antes y de después (sin saltos de línea alrededor) para que no deje huecos.

**Taxímetro:** los datos van separados con ` / `.

**Color:** está al principio, en `--c:#7DAFB8` (Locals). Para otro personaje, cambia solo ese código por el color de su grupo.

**Texto:** se puede escribir con saltos de línea normales entre párrafos. Lo que va pegado son las etiquetas del principio y del final; si metes saltos entre ellas, el foro los convierte en huecos en blanco.

**Cabecera:** para cambiar el GIF, sustituye la URL dentro de `background-image:url('...')`.

**Créditos:** la línea pequeña de abajo (`code by g4t0`) va incluida en la plantilla.
