<p align="center"><img src="img/banner.png" alt="SudoCop - Sudoku Crime Investigation"></p>

# SUDOCOP
### SUDOKU CRIME INVESTIGATION

**¿Quién es el culpable?** Sudoku de investigación con terror. Eres el detective: coloca a los sospechosos, escucha sus declaraciones y descubre quién estaba **a solas con la víctima**.

<p align="center">
  <img src="img/shots/es/01.jpg" width="23%"> <img src="img/shots/es/02.jpg" width="23%"> <img src="img/shots/es/04.jpg" width="23%"> <img src="img/shots/es/07.jpg" width="23%">
</p>

- 5 escenarios · 50 casos · 3 dificultades · 20 sospechosos · 9 idiomas
- 🌐 Web: https://santiatienza-collab.github.io/sudocop/ (`index.html` en la raíz, se publica con GitHub Pages)
- 🎬 Tráiler de 30 s en `video/`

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

- Tipografías en `fonts/`: **Stardos Stencil** (SIL Open Font License 1.1, `StardosStencil_OFL.txt`) y **Special Elite** (Apache 2.0, `SpecialElite_Apache2.txt`).
- Google Play y el logotipo de Google Play son marcas de Google LLC.
