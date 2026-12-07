# BANS — Offline-First Audio PWA

> **Web app audio progressiva (PWA) in stile Spotify per gestire playlist, bans e brani di animazione in campi estivi, GREST e attivita scout con supporto offline completo.**

🌐 **Live App:** [bans.grest2026.it](https://bans.grest2026.it) · [Mirror Vercel](https://bans-green.vercel.app)

---

## Caratteristiche Principali

- **Offline-First reale (`sw.js`):** Service Worker con caching completo degli asset e delle tracce audio per funzionare anche in assenza di segnale dati.
- **Generazione automatica playlist (`generate-playlist.js`):** script Node.js che indicizza automaticamente i file audio in `playlist.json`.
- **Zero framework:** interfaccia mobile-first reattiva in HTML5, CSS3 e JavaScript Vanilla installabile come app su iOS e Android (`manifest.json`).

## Utilizzo Rapido

1. Aggiungi i file audio nella cartella `Bans/`.
2. Rigenera la playlist:
   ```bash
   node generate-playlist.js
   ```
3. Apri in locale o distribuisci su hosting statico / Vercel.
