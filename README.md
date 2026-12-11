<div align="center">

  <img src="assets/icona_mdup-azzurra.png" alt="MdUp Logo" width="96" height="96">

  # MdUp — Editor Markdown

  **Editor e visualizzatore Markdown** con anteprima in tempo reale, toolbar di formattazione, gestione immagini ed esportazione PDF — tutto in un singolo file HTML.

  [![Live on Netlify](https://img.shields.io/badge/live-mdup.netlify.app-3d8fd4?style=for-the-badge&logo=netlify)](https://mdup.netlify.app/)
  [![License: MIT](https://img.shields.io/badge/license-MIT-3d8fd4?style=for-the-badge)](#-licenza)

  📘 [Documentazione per sviluppatori](AGENTS.md) — architettura, convenzioni e stato del progetto


</div>

---

## 📸 Anteprima

<img src="assets/screenshot-app.jpg" alt="Anteprima dell'app MdUp" width="100%">

---

## ✨ Caratteristiche

### 🖥️ Layout e interfaccia
- **Layout a tutta altezza**: editor e anteprima sfruttano tutto lo spazio disponibile
- **Divisore ridimensionabile** tra i due pannelli
- **Tre viste**: solo editor, editor + anteprima, solo anteprima
- **Tema chiaro/scuro** con preferenza salvata
- **Dimensione font regolabile** (80%–160%) per editor e anteprima
- **Scroll sincronizzato opzionale** tra editor e anteprima
- **Interfaccia moderna**: notifiche toast e avviso per modifiche non salvate
- **Schermo intero**: un click sul pulsante `⛶` nasconde le barre del browser, `Esc` per uscire
- **Responsive**: pannelli affiancati su desktop, impilati su mobile

### ✍️ Editing
- **Toolbar Markdown**: grassetto, corsivo, H1/H2, link, liste, citazione, codice, tabella
- **Scorciatoie da tastiera**: `Ctrl/Cmd+S` salva, `Ctrl/Cmd+B` grassetto, `Ctrl/Cmd+I` corsivo, `Ctrl/Cmd+K` link
- **Contatore parole e caratteri**
- **Drag & drop globale** di file `.md`/`.txt` o immagini
- **Salvataggio modifiche** in `.md` (File System Access API con fallback download)

### 🖼️ Gestione immagini
- Caricamento multiplo di immagini
- Galleria di miniature accanto al pulsante di caricamento
- Inserimento nel testo con un click sulla miniatura
- Rimozione immagini con un click
- Incorporamento automatico nel PDF

### 📄 Esportazione
- **Stampa / PDF testuale**: usa la stampa del browser per generare un PDF con testo selezionabile e ricercabile
- **Esporta PDF (immagine)**: resa grafica fedele tramite html2pdf.js
- **Impaginazione A4** con controllo delle interruzioni di pagina e prevenzione dei titoli orfani
- **Anteprima in tempo reale** durante la digitazione

---

## 🚀 Come iniziare

1. **Scarica** `index.html`
2. **Apri** il file in un browser moderno
3. **Carica** un file `.md`, `.markdown` o `.txt` tramite drag & drop o il pulsante
4. **Modifica** il contenuto nell'editor
5. **Visualizza** l'anteprima formattata in tempo reale
6. **Aggiungi** immagini se necessario
7. **Salva** il `.md` o **esporta** in PDF

> 💡 Puoi usare l'app direttamente online tramite il deploy su Netlify (vedi badge in alto).

---

## ⌨️ Scorciatoie da tastiera

| Scorciatoia | Azione |
| --- | --- |
| `Ctrl/Cmd + S` | Salva il file `.md` |
| `Ctrl/Cmd + B` | Grassetto |
| `Ctrl/Cmd + I` | Corsivo |
| `Ctrl/Cmd + K` | Link |
| `Esc` | Esce dalla modalità schermo intero |

---

## 📁 Formati supportati

**File di input**
- `.md` — Markdown standard
- `.markdown` — Markdown con estensione estesa
- `.txt` — Testo semplice

**Immagini**
- JPG/JPEG, PNG, GIF, SVG

**Output**
- `.md` — salvataggio delle modifiche
- `.pdf` — PDF immagine (html2pdf) o PDF testuale (stampa del browser)

---

## 🌐 Compatibilità browser

| Browser | Supporto |
| --- | --- |
| Chrome / Chromium | ✅ Versioni recenti |
| Edge | ✅ Versioni recenti |
| Firefox | ✅ Versioni recenti |
| Safari | ✅ Versioni recenti (16.4+) |

Il salvataggio diretto tramite File System Access API è disponibile nei browser basati su Chromium; sugli altri viene usato il download classico.

---

## 🧱 Tecnologie utilizzate

- **HTML5** — struttura e drag & drop API
- **CSS3** — temi, layout responsive, stili di stampa
- **JavaScript ES6** — logica dell'applicazione
- **Marked.js** — parsing Markdown
- **html2pdf.js** (html2canvas + jsPDF) — esportazione PDF con resa grafica

---

## 📡 Nota sull'uso offline

L'app non invia dati a server: file, immagini e modifiche restano nel browser. Le librerie `marked` e `html2pdf` sono però caricate da CDN, quindi **la prima apertura richiede una connessione internet** (poi possono essere servite dalla cache). Per un uso completamente offline, scarica le librerie accanto a `index.html` e aggiorna i percorsi `<script>`.

---

## 🔒 Privacy

- Nessun dato trasmesso a server esterni
- Nessun cookie o analytics
- File elaborati solo localmente nel browser

---

## 📄 Licenza

Questo progetto è distribuito sotto licenza MIT — vedi il file `license` per i dettagli.

## 🙏 Ringraziamenti

- **Marked.js** — parser Markdown veloce e affidabile
- **html2pdf.js / jsPDF / html2canvas** — generazione PDF client-side
- **Community Markdown** — per la sintassi standardizzata

---

<div align="center">

**Creato per semplificare la vita degli scrittori Markdown** 💙

</div>
