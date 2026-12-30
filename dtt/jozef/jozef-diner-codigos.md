# Sunny Side Up · tablilla de diner

Plantilla para el foro **Don't think twice**, para posts de día: foto con filtro cálido de película vieja, suelo de cuadros, rótulo de capítulo y comandas de diner. Pareja de día de la [plantilla de taxi](jozef-taxi-codigos.md).

CSS: [`dtt/jozef/jd.css`](jd.css), cargado desde jsDelivr con la versión fijada al commit `4372922`.

---

## Plantilla

```html
<style>@import url('https://cdn.jsdelivr.net/gh/g4t0eneltejado/recursos-rol@4372922/dtt/jozef/jd.css');</style><div class="jd"><div class="jd-h" style="background-image:url('https://i.ibb.co/LdY2zN6D/desierto.png')">Sunny Side Up</div><div class="jd-k"></div><div class="jd-c"><i>Capítulo uno</i>TÍTULO DEL CAPÍTULO</div><div class="jd-m"><p><i>Fecha</i>DÍA</p><p><i>Hora</i>HORA</p><p style="flex:1.8"><i>Lugar</i>LUGAR</p></div><div class="jd-t">TEXTO DEL POST AQUÍ.

[b]—Diálogo.[/b]</div></div>
```

## Piezas sueltas

Se pegan dentro del texto del post, sin saltos de línea justo antes ni justo después.

**Comanda**

```html
<div class="jd-r">2 cafés solos<br>1 tortitas</div>
```

**Comanda con huella de sangre**

```html
<div class="jd-r x">2 cafés solos<br>1 tortitas</div>
```

**Cambio de escena**

```html
<div class="jd-s"></div>
```

---

## Cómo usarla

**Título del tema:** dentro de `<div class="jd-h" ...>`. Para frases largas, usa `class="jd-h l"`.

**Capítulo:** cambia el número y el título en cada post. Si no lo quieres, borra todo el `<div class="jd-c">...</div>`.

**Imagen:** cambia la URL de `background-image`. Tamaño ideal: 1120 x 540 px. El filtro se aplica solo.

**Intensidad del filtro:** en `jd.css`, el `opacity` de `.jd-h:after` (`.2` casi natural, `.4` actual, `.7` muy amarillo).

**Diálogos:** `[b]...[/b]`. Salen siempre en el rojo del título del capítulo (`#a8281a`), sea cual sea el grupo. Para usar otro color en un post: `<div class="jd" style="--d:#XXXXXX">`.

**Créditos:** `code by g4t0` sale solo al final.

---

## Si cambias el CSS

Edita `dtt/jozef/jd.css`, copia los 7 primeros caracteres del nuevo commit y cámbialos por `4372922` en la línea del `@import`. Los posts antiguos siguen con su versión.

Hasta diciembre de 2026 este CSS estaba en `dtt/`. Los posts con un commit anterior a `4372922` usan la ruta vieja y siguen funcionando: si les cambias el commit, cambia también la ruta a `dtt/jozef/`.
