# Fridge List (Lista dal Frigo)

Web app per il telefono: fotografi frigo, freezer e dispensa, e Claude confronta le foto con le scorte abituali di casa e prepara la lista della spesa divisa per negozio (Amazon Fresh, Ametller Origen e Herbolario Navarro tramite Glovo).

## Come funziona
- `index.html`: tutta l'app. Le scorte di casa sono nell'elenco `RULES` in cima allo script: per cambiare prodotti o quantità si modifica lì.
- La chiave API di Anthropic si inserisce nell'app e resta salvata solo sul telefono. Non è mai nel repository.
- Le foto vengono ridotte a 1568 px prima dell'invio, per contenere il costo di ogni lista.
- `manifest.webmanifest`, `sw.js` e le icone permettono di aggiungerla alla schermata Home.

## Pubblicazione
1. Settings → General → Danger Zone → Change visibility → Public (GitHub Pages gratuito richiede un repository pubblico).
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.

Indirizzo: https://gvaccaro2000.github.io/grocery-app/
