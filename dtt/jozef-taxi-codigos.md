# Józef "Mike" Rutkowski · plantilla de post

Plantilla única para el foro **Don't think twice**: créditos de apertura estilo *Drive*, con imagen de cabecera, título en neón y datos del tema en línea de taxímetro. Siempre oscura y con el CSS dentro (no depende de ningún archivo externo). La radio va aparte para pegarla en el texto cuando haga falta.

---

## Plantilla

```html
<style>@import url('https://fonts.googleapis.com/css2?family=Mr+Dafoe&family=Share+Tech+Mono&family=Cormorant+Garamond:wght@500;700&display=swap');.jz{--c:#7DAFB8;max-width:560px;margin:auto;padding-bottom:14px;background:#141218!important;color:#cfc9d6!important;font:500 16px/1.7 'Cormorant Garamond',serif!important;text-align:justify}.jz-h{height:190px;padding-top:56px;box-sizing:border-box;display:flex;align-items:center;justify-content:center;background:center/cover;box-shadow:inset 0 -70px 50px #141218,inset 0 50px 40px #0008}.jz-h span{font:58px 'Mr Dafoe',cursive;color:var(--c);text-shadow:0 0 6px var(--c),0 0 30px var(--c)}.jz-m,.jz-c{text-align:center;font:11px 'Share Tech Mono',monospace;letter-spacing:3px;text-transform:uppercase;color:#8d8599}.jz-m{padding:12px 0 20px}.jz-t{padding:0 32px}.jz b,.jz strong{color:var(--c);text-shadow:0 0 4px color-mix(in srgb,var(--c) 35%,transparent)}.jz-c{margin-top:22px;font-size:8px;text-transform:none;color:#6b6575}</style><div class="jz"><div class="jz-h" style="background-image:url('https://yourimageshare.com/ib/BcMJxwRRvm.png')"><span>Night Crawler</span></div><div class="jz-m">FECHA / HORA / LUGAR / con PERSONAJE</div><div class="jz-t">TEXTO DEL POST AQUÍ.

[b]—Diálogo.[/b]</div><div class="jz-c">code by g4t0</div></div>
```

## Radio

Se pega dentro del texto del post, donde haga falta. Lleva su propio estilo y coge sola el color de la plantilla.

```html
<style>.jz-r{margin:10px 0;padding:8px 12px;border-left:2px solid var(--c);background:#1b1821;font:12px/1.5 'Share Tech Mono',monospace;text-align:left;animation:jzr 1.4s steps(2,start) infinite}.jz-r:before{content:'DISPATCH \2301  ';color:var(--c)}@keyframes jzr{to{border-color:transparent}}</style><div class="jz-r">Unidad 47, recogida en Oxford Street esquina con Crown. ¿Me copias?</div>
```

---

## Cómo usarla

**Diálogos:** `[b]...[/b]`. Salen en el color del grupo con un brillo suave. Para más o menos brillo, cambia el `35%` de `color-mix(...)` (0% = sin brillo).

**Color:** está al principio, en `--c:#7DAFB8` (Locals). Para otro personaje, cambia solo ese código por el color de su grupo.

**Título:** va dentro de `<span>...</span>`. Su altura se ajusta con `padding-top:56px` (menos = más arriba, más = más abajo).

**Radio:** se pueden poner varias en el mismo post. Pégala sin saltos de línea justo antes ni justo después para que no deje huecos. El símbolo ⌁ va escrito como `\2301` porque el foro estropea el carácter si se pone tal cual.

**Texto:** se puede escribir con saltos de línea normales entre párrafos. Lo que va pegado son las etiquetas del principio y del final.

**Cabecera:** para cambiar la imagen, sustituye la URL dentro de `background-image:url('...')`.

**Créditos:** la línea pequeña de abajo (`code by g4t0`) va incluida en la plantilla. Su color es `#6b6575`.
