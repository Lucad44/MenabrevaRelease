# Menabreva: build di produzione

Questa cartella contiene il sito **già compilato**, pronto da pubblicare su Hostinger.
Il codice sorgente è nel repository `Menabreva` (cartella `Menabreva/`).

> **Non modificare qui i file a mano**: verrebbero sovrascritti alla prossima build.
> Cambia i testi nel sorgente e rigenera (vedi sotto).

## Pubblicare su Hostinger

Hostinger serve file statici da `public_html`: carica **il contenuto** di questa cartella (non la cartella stessa), tranne `README.md` e la cartella `.git`.

**Con il File Manager (hPanel)**
1. hPanel → *Siti web* → *Gestisci* → *File Manager* → apri `public_html`.
2. Elimina i file del sito precedente (se presenti).
3. Comprimi in ZIP il contenuto di questa cartella sul tuo computer, caricalo in `public_html` e scegli *Estrai*.
4. Controlla che il file **`.htaccess`** sia presente in `public_html` (è nascosto: nel File Manager attiva "Mostra file nascosti"), e anche `_astro/.htaccess`.

**Con FTP (es. FileZilla)**
1. Credenziali in hPanel → *File* → *Account FTP*.
2. Abilita la visualizzazione dei file nascosti (FileZilla: *Server → Forza visualizzazione file nascosti*).
3. Trascina tutto il contenuto di questa cartella dentro `public_html`, sovrascrivendo.

**Dopo il caricamento**
- Attiva l'SSL gratuito in hPanel → *Sicurezza* → *SSL*. Il `.htaccess` reindirizza già tutto su HTTPS.
- Apri il sito, prova una pagina inesistente (deve comparire la pagina 404 del sito) e il vecchio indirizzo `/courses` (deve portare a `/corsi-kitesurf/`).
- Invia la sitemap in Google Search Console: `https://TUODOMINIO/sitemap.xml`.

## Cosa contiene il `.htaccess`

- Redirect HTTP → HTTPS (e blocchi pronti, commentati, per forzare www / non-www)
- URL puliti: `/faq` → `/faq/`, `/pagina/index.html` → `/pagina/`
- Redirect 301 dai vecchi URL del sito precedente (`/courses`, `/teacher`, `/accommodation`, `/camp`, `/contact`)
- Pagina 404 personalizzata (`/404.html`)
- Compressione gzip/brotli, cache di 1 anno per gli asset con hash in `/_astro/`, HTML sempre aggiornato
- Header di sicurezza di base

## Rigenerare la build

Nel repository sorgente (`Menabreva/Menabreva`), con Node 20+:

```bash
npm install
SITE_URL=https://www.tuodominio.it npm run release
```

`npm run release` compila il sito e copia il risultato qui, eliminando i file delle build precedenti.
Poi fai commit in questo repository e carica di nuovo su Hostinger.

> ⚠️ Questa build usa ancora il dominio segnaposto `https://www.menabreva.example` (canonical, sitemap, Open Graph).
> Rigenera con il dominio vero prima di pubblicare. Vedi `PLACEHOLDERS.md` nel sorgente.
