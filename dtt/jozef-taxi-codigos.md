# Józef "Mike" Rutkowski · plantilla de post

Plantilla única para el foro **Don't think twice**: créditos de apertura estilo *Drive*, con imagen de cabecera, título en neón y datos del tema en línea de taxímetro. Siempre oscura y con el CSS dentro (no depende de ningún archivo externo). La radio va aparte para pegarla en el texto cuando haga falta.

---

## Plantilla

```html
<style>@import url('https://fonts.googleapis.com/css2?family=Mr+Dafoe&family=Share+Tech+Mono&family=Cormorant+Garamond:wght@500;700&display=swap');.jz{--c:#7DAFB8;max-width:560px;margin:auto;padding-bottom:14px;overflow:hidden;background:#141218!important;color:#cfc9d6!important;font:500 16px/1.7 'Cormorant Garamond',serif!important;text-align:justify}.jz-h{height:190px;padding:56px 30px 0;box-sizing:border-box;display:flex;align-items:center;justify-content:center;text-align:center;background:center/cover;box-shadow:inset 0 -70px 50px #141218,inset 0 50px 40px #0008;font:58px/1.05 'Mr Dafoe',cursive;color:var(--c);text-shadow:0 0 6px var(--c),0 0 30px var(--c)}.jz-h.l{font-size:34px;text-shadow:0 0 5px var(--c),0 0 18px var(--c)}.jz-m{padding:12px 0 20px;text-align:center;font:11px 'Share Tech Mono',monospace;letter-spacing:3px;text-transform:uppercase;color:#8d8599}.jz-t{padding:0 32px}.jz b,.jz strong{color:var(--c);text-shadow:0 0 4px color-mix(in srgb,var(--c) 35%,transparent)}.jz:after{content:'code by g4t0';display:block;margin-top:22px;text-align:center;font:8px 'Share Tech Mono',monospace;letter-spacing:3px;color:#6b6575}</style><div class="jz"><div class="jz-h" style="background-image:url('https://yourimageshare.com/ib/BcMJxwRRvm.png')">Night Crawler</div><div class="jz-m">FECHA / HORA / LUGAR / con PERSONAJE</div><div class="jz-t">TEXTO DEL POST AQUÍ.

[b]—Diálogo.[/b]</div></div>
```

## Radio

Se pega dentro del texto del post, donde haga falta. Lleva su propio estilo y coge sola el color de la plantilla.

```html
<style>.jz-r{margin:10px 0;padding:8px 12px;border-left:2px solid var(--c);background:#1b1821;font:12px/1.5 'Share Tech Mono',monospace;text-align:left;animation:jzr 1.4s steps(2,start) infinite}.jz-r:before{content:'DISPATCH \2301  ';color:var(--c)}@keyframes jzr{to{border-color:transparent}}</style><div class="jz-r">Unidad 47, recogida en Oxford Street esquina con Crown. ¿Me copias?</div>
```

---

## Cómo usarla

**Título:** va directamente dentro de `<div class="jz-h" ...>`. Para frases largas, añade una `l` a la clase (`class="jz-h l"`): el título baja a 34 px, se reparte en dos líneas y brilla menos. La altura se ajusta con el primer número de `padding:56px 30px 0` (menos = más arriba, más = más abajo).

**Diálogos:** `[b]...[/b]`. Salen en el color del grupo con un brillo suave. Para más o menos brillo, cambia el `35%` de `color-mix(...)` (0% = sin brillo).

**Color:** está al principio, en `--c:#7DAFB8` (Locals). Para otro personaje, cambia solo ese código por el color de su grupo.

**Radio:** se pueden poner varias en el mismo post. Pégala sin saltos de línea justo antes ni justo después para que no deje huecos. El símbolo ⌁ va escrito como `\2301` porque el foro estropea el carácter si se pone tal cual.

**Texto:** se puede escribir con saltos de línea normales entre párrafos. Lo que va pegado son las etiquetas del principio y del final.

**Cabecera:** para cambiar la imagen, sustituye la URL dentro de `background-image:url('...')`.

**Créditos:** `code by g4t0` sale solo al final, desde el CSS (`.jz:after`); no hace falta ponerlo en el HTML.
