# AGENTS.md — MdUp / MarkDown-Viewer

Documento di riferimento per le sessioni di sviluppo. Contiene architettura, convenzioni e lo stato attuale del progetto.

---

## 📋 Cos'è MdUp

App web **statica** (HTML/CSS/JS in un singolo file `index.html`): **editor e visualizzatore Markdown** con anteprima in tempo reale, toolbar, gestione immagini, temi chiaro/scuro ed esportazione PDF. Funziona **completamente nel browser**, senza backend.

- **Deploy online:** https://mdup.netlify.app/
- **Repository:** `github.com/Dario-Fe/MarkDown-Viewer` (branch stabile = `main`)
- **Tema app:** azzurro (`#3d8fd4`) — coerente in tutta l'interfaccia

---

## 🏗️ Architettura

- **Un solo file:** `index.html` (~78 KB, ~2200 righe). Tutto inline: `<style>`, `<body>`, `<script>`.
- **Nessun build.** Netlify serve direttamente dalla root (`publish = "./"`).
- **Librerie esterne via CDN** (Cloudflare):
  - `marked` (4.3.0) — parsing Markdown → HTML
  - `html2pdf.js` (0.10.1) — esportazione PDF (html2canvas + jsPDF)
- **Uso offline:** le librerie CDN richiedono internet alla prima apertura. Per offline totale, scaricarle in `assets/` e aggiornare i `<script src>`.

---

## 📁 Struttura del repository

```
.
├── index.html              # L'app intera (HTML + CSS + JS inline)
├── README.md               # Docs visive (logo, screenshot, link live)
├── license                 # Licenza MIT
├── favicon.ico             # Vero ICO Windows (16/32/48px) — resta nella ROOT
├── netlify.toml            # Config deploy Netlify (redirect + MIME PWA + cache)
├── manifest.json           # Manifest PWA (allineato allo stile JobUp)
└── assets/                 # Tutte le immagini dell'app
    ├── favicon-16x16.png
    ├── favicon-32x32.png
    ├── apple-touch-icon.png
    ├── android-chrome-192.png
    ├── site-icon-512.png
    ├── icona_mdup-azzurra.png   # Sorgente PNG (1024×1024) delle icone
    └── screenshot-app.jpg        # Screenshot per il README
```

> ⚠️ **`favicon.ico` resta nella ROOT** (non in `assets/`): alcuni browser lo cercano automaticamente in `/favicon.ico`.

---

## 🎨 Sistema di design (tema)

Variabili CSS in `:root` (chiaro) e `[data-theme="dark"]`. Per cambiare i colori dell'intera app, modifica **solo** queste.

| Variabile | Chiaro | Scuro |
|---|---|---|
| `--accent` | `#3d8fd4` | `#7fb4e0` |
| `--accent-strong` | `#2f7bc0` | `#3d8fd4` |
| `--header-bg` | `linear-gradient(135deg, #2563a0, #3d8fd4)` | `linear-gradient(135deg, #12324d, #2563a0)` |

Gli elementi che usano `--accent` (bottoni upload/save/pdf, toolbar MD, bordi focus, view-switch, toggle tema) ereditano il colore automaticamente.

---

## ⚙️ Header (struttura)

```
<header>
  [a sinistra]  header-left → header-title (icona 26px + titolo "MdUp - Editor Markdown")
                             → header-subtitle ("Carica e visualizza i tuoi file .md...")
  [a destra]    header-actions:
                - font-ctrl:      A−, 100%, A+
                - view-switch:    ✏️ (editor), ⬓ (split), 👁️ (anteprima)
                - syncBtn:        🔗 (sincronizza scorrimento)
                - themeBtn:       🌙 (cambia tema)
                - fullscreenBtn:  ⛶ (schermo intero)
```

### Responsive header (`@media`)
- **≤ 900px:** il layout diventa a colonna; le **3 icone di `view-switch` restano visibili** e si **impilano verticalmente** (⚠️ sotto i 720px). NON usare `display:none` sulle icone della view.
- **≤ 640px:** hide il sottotitolo, hide il bottone `100%`, padding header ridotto.
- `#syncBtn`, `#themeBtn`, `#fullscreenBtn`: **mai nascosti** — restano visibili.

> ⚠️ **Regola non infrangibile:** le 3 icone della `view-switch` **non devono mai sparire**. Sotto 720px si impilano verticalmente.

---

## ⌨️ Scorciatoie tastiera

| Scorciatoia | Azione |
|---|---|
| `Ctrl/Cmd + S` | Salva il file `.md` |
| `Ctrl/Cmd + B` | Grassetto (`**`) |
| `Ctrl/Cmd + I` | Corsivo (`*`) |
| `Ctrl/Cmd + K` | Link (`[...](url)`) |
| `Esc` | Esce da schermo intero |

---

## 🧩 Funzioni JS principali (in `index.html`)

| Funzione | Scopo |
|---|---|
| `showToast` | Notifiche toast temporanee |
| `applyTheme` / `applyFontScale` | Applica tema e dimensione font (salvati in localStorage) |
| `toggleFullscreen` / `updateFullscreenBtn` | Schermo intero + stato pulsante |
| `setSyncScroll` / `syncScroll` | Scroll sincronizzato editor↔anteprima |
| `setView` | Cambio vista (editor / split / anteprima) |
| `handleFileLoad` / `handleFile` | Caricamento file `.md`/`.txt` (drag & drop + input) |
| `addImages` / `displayImageThumbnail` / `insertImageMarkdown` / `removeImage` | Gestione galleria immagini |
| `updateStats` | Contatore parole/caratteri |
| `replaceSelection` / `wrapSelection` / `prefixLines` | Utilità formattazione toolbar |
| `applyMarkdown` / `updatePreview` | Rendering anteprima in tempo reale |
| `checkForChanges` | Avviso modifiche non salvate |
| `saveMarkdown` | Salvataggio (File System Access API, fallback download) |
| `exportToPDF` | Esportazione PDF (immagine via html2pdf) |
| `formatFileSize` | Formattazione dimensione file |

---

## 🖼️ Immagine / icona

- **Sorgente:** `assets/icona_mdup-azzurra.png` (1024×1024, azzurro `#699ECA`) — penna + sigla "MD".
- **Favicon header:** in `index.html` punta a `assets/favicon-32x32.png` (26px, non alla fonte 1024px).
- **`favicon.ico` (root):** **vero ICO Windows** con 3 risoluzioni (16/32/48px) derivate dalla fonte. Non è un PNG rinominato.
- **PWA:** `manifest.json` + meta tag (`theme-color`, `apple-mobile-web-app-capable`) in `index.html`. Netlify serve `manifest.json` con MIME `application/manifest+json` (vedi `netlify.toml`).

> ⚠️ Per **rigenerare le icone** dalla fonte, serve uno strumento di rendering (Pillow/Python o Node+sharp). Python 3.14 è installato ma **Pillow 11+ ha rimosso il supporto ICO** → per il `.ico` serve Pillow <11 o un generatore ICO manuale (struttura nativa Windows: ICONDIR + DIR_ENTRY + dati PNG).

---

## 🔧 Deploy (Netlify)

- **Branch stabile:** `main` (contiene l'app pubblica).
- **Config:** `netlify.toml` con `publish = "./"`, redirect `/*`→`/index.html`, MIME PWA, cache icone.
- **Workflow:** lavoro su branch di sviluppo → merge in `main` (con `--allow-unrelated-histories` se le storie divergono) → push. Deploy automatico in 1-2 min.

---

## 🚫 File NON tracciati (gitignore)

- `*.lnk` — collegamenti Windows creati dal sistema (es. quando si associa l'icona).
- `node_modules/`, `package.json`, `package-lock.json` — dipendenze (eventuali, non serve committarle).
- `.cache/`, `.tmp/`, `*.log`, `.DS_Store`, `Thumbs.db`.

---

## ✅ Checklist per modifiche

1. Lavora su un branch (es. `modifiche-locali`), mai direttamente su `main` se non pronto.
2. Per cambiare i colori → modifica le variabili CSS in `:root` / `[data-theme="dark"]`.
3. Per l'header → **non nascondere mai** le icone della `view-switch`; rispetta i breakpoint 900/720/640px.
4. Mantieni le icone in `assets/` (tranne `favicon.ico` che resta nella root).
5. Commit locale → verifica che nulla di `node_modules`/`*.lnk` entri → merge in `main` → push.
6. Verifica online su https://mdup.netlify.app/ dopo il deploy.

---

## 📅 Note storia recente (2025-12-11)

- Palette cambiata da viola a **azzurra** (#699ECA → #3d8fd4), coer con l'icona.
- Header: brand "MdUp - Editor Markdown", icona 26px, sottotitolo sotto al titolo.
- `view-switch`: le 3 icone restano visibili e si impilano sotto i 720px.
- `favicon.ico` ricreato come **vero ICO Windows** (prima era un PNG rinominato).
- `manifest.webmanifest` → rinominato in `manifest.json` (allineato a JobUp).
- Tutte le immagini ordinate in `assets/`.
- Aggiunto `netlify.toml` e link deploy al README.
