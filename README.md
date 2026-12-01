# Pretpakket – verkoopsite

Statische site (geen build) voor GitHub Pages: `index.html`, `stijl.css`, `beelden/` en `lettertypes/` (Archivo, OFL).
Bij elke push naar `main` publiceert `.github/workflows/pages.yml` de site op
`https://joranensimon.github.io/pretpakket-site/`.

- Prijzen staan in `index.html` (blok Prijzen en de rekenhulp onderaan). Houd ze gelijk met `src/webshop.js` in de app.
- De downloadknop (`id="download"`) wijst naar de laatste release van `joranensimon/pretpakket-updates`.
- Lokaal bekijken: `npx serve .` of `python3 -m http.server` en open http://localhost:8000.
