# SudoCop

Sudoku de investigación con terror. Eres el detective: coloca a los sospechosos, escucha sus declaraciones y descubre quién estaba **a solas con la víctima**.

- 5 escenarios · 50 casos · 3 dificultades · 20 sospechosos · 9 idiomas
- Web: `index.html` en la raíz (se publica con GitHub Pages)

## Poner los enlaces de descarga

Abre `index.html`, busca el bloque `ENLACES` (cerca del final) y rellena:

```js
const LINKS = {
  play: "https://play.google.com/store/apps/details?id=com.sudocop.miapp",
  mac: "https://…",       // enlace de descarga para Mac
  privacy: "https://…"    // política de privacidad
};
const PLAY_PUBLISHED = false;   // cámbialo a true cuando la app esté publicada
```

Mientras un enlace esté vacío (o `PLAY_PUBLISHED` sea `false`), el botón se muestra como «Próximamente» y no se puede pulsar.

## Licencias

- Tipografía **Stardos Stencil + Special Elite**: SIL Open Font License 1.1 (`fonts/OFL.txt`).
- Google Play y el logotipo de Google Play son marcas de Google LLC.
