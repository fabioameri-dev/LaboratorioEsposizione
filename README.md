# Laboratori di Digitalizzazione A/D (PWA)

Applicazione web progressiva (**PWA**) per il **Corso di Tecniche di Ripresa – prof. Fabio Amerio**.

Include:
- **Simulatore Segnale Temporale (1D)**: campionamento in Hz, quantizzazione in bit, ascolto audio comparato (analogico vs digitale) e visualizzazione dell'aliasing.
- **Simulatore Immagine e Video (2D)**: campionamento spaziale su sensore Monocromatico o Bayer RGGB, filtro OLPF e oscilloscopio scanline (mV, IRE, 8 bit, 10 bit).
- **Schede di approfondimento** interattive con esportazione per Word (`.doc`) e stampa PDF.
- **Supporto offline e installazione** su desktop, Android e iOS come app standalone.

---

## Struttura dei file

```text
├── index.html                  # Applicazione principale (con registrazione Service Worker)
├── manifest.json               # Manifesto PWA (percorsi relativi per GitHub Pages)
├── sw.js                       # Service Worker per funzionamento offline
├── .nojekyll                   # Disabilita elaborazione Jekyll su GitHub Pages
├── README.md                   # Guida alla pubblicazione
└── icons/
    ├── icon.svg
    ├── icon-192.png
    ├── icon-512.png
    ├── icon-maskable-512.png
    └── apple-touch-icon.png
```

---

## Come pubblicare su GitHub Pages

1. Crea un nuovo repository su GitHub (es. `laboratorio-digitalizzazione`).
2. Estrai il contenuto di questo archivio ZIP e carica tutti i file e la cartella `icons/` **nella cartella principale (root)** del repository (puoi usare *Add file → Upload files* su GitHub oppure `git push`).
3. Nel repository GitHub vai su **Settings → Pages**.
4. In **Build and deployment → Source**, seleziona **Deploy from a branch**.
5. Seleziona il branch `main` e la cartella `/ (root)`, quindi clicca **Save**.
6. Attendi 1–2 minuti: l'app sarà pubblicata su `https://<tuo-username>.github.io/<nome-repository>/`.

### Installazione come App (PWA)
- **Desktop (Chrome / Edge):** apri il link GitHub Pages e clicca su **Installa App** nella barra superiore oppure sull'icona di installazione nella barra degli indirizzi.
- **Android (Chrome):** menu `⋮` → *Aggiungi a schermata Home / Installa app*.
- **iPhone / iPad (Safari):** pulsante *Condividi* → *Aggiungi alla schermata Home*.
