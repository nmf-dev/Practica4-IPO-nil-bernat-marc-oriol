# Card base · Presentación IPO (colores PickUpTCM)

Copiad cada bloque en su fichero, en la misma carpeta:

```
proyecto/
├── index.html
├── styles.css
└── img/        ← vuestras imágenes
```

## Colores

| Variable       | Color     | Uso                          |
|----------------|-----------|------------------------------|
| `--brand`      | `#0f2d52` | Azul oscuro, títulos         |
| `--yellow`     | `#f7c51e` | Amarillo PickUpTCM, detalles |
| `--accent`     | `#e5323b` | Rojo, errores / avisos       |
| `--brand-soft` | `#e7eef7` | Fondo de imagen vacía        |

## Variantes

- `.card` → card normal (blanca)
- `.card.dark` → card destacada (texto sobre azul)
- `<span class="tag">` → etiqueta amarilla opcional (Práctica 1, Equipo…)

---

## `styles.css`

```css
/* Paleta PickUpTCM */
:root {
  --brand: #0f2d52;      /* azul oscuro TecnoCampus */
  --brand-soft: #e7eef7;
  --yellow: #f7c51e;     /* amarillo PickUpTCM */
  --accent: #e5323b;     /* rojo (errores / avisos) */
  --text: #141b25;
  --muted: #667080;
  --line: #e3e7ee;
  --bg: #f5f7fa;
}

body {
  margin: 0;
  padding: 40px 20px;
  background: var(--bg);
  font-family: "Segoe UI", system-ui, sans-serif;
  color: var(--text);
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 24px;
  max-width: 1000px;
  margin: 0 auto;
}

/* ---------- CARD BASE ---------- */
.card {
  background: #fff;
  border: 1px solid var(--line);
  border-radius: 16px;
  overflow: hidden;
  box-shadow: 0 2px 6px rgba(15, 45, 82, 0.08);
  transition: transform 0.2s, box-shadow 0.2s;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 24px rgba(15, 45, 82, 0.16);
}

.card img {
  display: block;
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  background: var(--brand-soft);
  border-bottom: 4px solid var(--yellow);
}

.card .container {
  padding: 16px 18px 20px;
}

.card h4 {
  margin: 0 0 6px;
  font-size: 18px;
  color: var(--brand);
}

.card p {
  margin: 0;
  font-size: 14px;
  color: var(--muted);
}
v
/* Etiqueta opcional (Práctica 1, 2...) */
.card .tag {
  display: inline-block;
  margin-bottom: 10px;
  padding: 3px 10px;
  border-radius: 999px;
  background: var(--yellow);
  color: var(--brand);
  font-size: 12px;
  font-weight: 700;
}

/* Variante destacada: texto sobre azul */
.card.dark .container { background: var(--brand); }
.card.dark h4 { color: #fff; }
.card.dark p { color: #c9d6e6; }
```

---

## `index.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>IPO · Presentación</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>

  <div class="cards">

    <div class="card">
      <img src="img/img_avatar.png" alt="Avatar">
      <div class="container">
        <span class="tag">Equipo</span>
        <h4><b>John Doe</b></h4>
        <p>Architect &amp; Engineer</p>
      </div>
    </div>

    <div class="card">
      <img src="img/practica1.png" alt="Captura de la práctica 1">
      <div class="container">
        <span class="tag">Práctica 1</span>
        <h4><b>Benchmarking y prototipo</b></h4>
        <p>PickUpTCM · bocetos y evaluación heurística</p>
      </div>
    </div>

    <div class="card dark">
      <img src="img/practica3.png" alt="Captura de la práctica 3">
      <div class="container">
        <span class="tag">Práctica 3</span>
        <h4><b>Prototipo HTML</b></h4>
        <p>Flujo completo de pedido</p>
      </div>
    </div>

  </div>

</body>
</html>
```

## Añadir una card nueva

Copiad este bloque dentro de `<div class="cards">`:

```html
<div class="card">
  <img src="img/vuestra-imagen.png" alt="Descripción de la imagen">
  <div class="container">
    <span class="tag">Etiqueta</span>
    <h4><b>Título</b></h4>
    <p>Descripción corta</p>
  </div>
</div>
```
