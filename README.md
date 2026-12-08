# Simulatore Profondità di Campo (DoF) — PWA

Versione **Progressive Web App (PWA)** del simulatore fotografico interattivo (*Corso di Fotografia Accademia Albertina 2026 — prof. F. Amerio*).

## Contenuto del pacchetto
- `index.html`: applicazione con meta tag PWA, collegamento al manifest e registrazione del Service Worker.
- `manifest.json`: configurazione dell'app installabile (nome, colori, modalità `standalone`, icone).
- `sw.js`: Service Worker per il caching offline (asset locali + cache runtime per Tailwind CSS e Google Fonts).
- `icons/`: icone PNG (`192x192`, `512x512`, `maskable`) e vettoriale (`icon.svg`).

## Come testare in locale
Le PWA richiedono un contesto sicuro (`https://` o `http://localhost`). Non aprire `index.html` con doppio clic (`file://`), ma avvia un piccolo server locale nella cartella estratta:

```bash
python3 -m http.server 8000
```

Poi apri `http://localhost:8000` su Chrome o Edge e clicca su **Installa App** (o sull'icona di installazione nella barra degli indirizzi).

## Pubblicazione online
Carica l'intero contenuto della cartella su un hosting HTTPS gratuito come **GitHub Pages**, **Netlify** o **Vercel** per renderla installabile su Android, iOS (Safari -> *Condividi* -> *Aggiungi alla schermata Home*) e desktop.
