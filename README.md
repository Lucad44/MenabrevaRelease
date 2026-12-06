# Menabreva: build di produzione

Questa cartella contiene il sito **già compilato** per **https://menabreva.com**, pronto da pubblicare su Hostinger.
Il codice sorgente è nel repository `Menabreva` (cartella `Menabreva/`).

> **Non modificare qui i file a mano**: verrebbero sovrascritti alla prossima build.
> Cambia i testi nel sorgente e rigenera (vedi sotto).

## Pubblicare su Hostinger

Hostinger serve file statici da `public_html`: carica **il contenuto** di questa cartella (non la cartella stessa), tranne `README.md` e la cartella `.git`.

**Con Git (consigliato: si aggiorna con un clic)**
1. hPanel → *Siti web* → *Gestisci* → *Avanzate* → *Git*.
2. Repository: l'URL di questo repository GitHub; branch: `main`; cartella: lasciala vuota (= `public_html`). `public_html` deve essere vuota la prima volta.
3. Se il repository è privato, copia la *chiave SSH* che Hostinger mostra nella stessa pagina e aggiungila su GitHub → repository → *Settings* → *Deploy keys* (per un repository pubblico non serve).
4. Premi *Deploy*. Per gli aggiornamenti futuri basta ripremere *Deploy* (o attivare l'*Auto deployment* con il webhook indicato da Hostinger).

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
- Collega il dominio `menabreva.com` al sito e attiva l'SSL gratuito in hPanel → *Sicurezza* → *SSL* (per `menabreva.com` e `www.menabreva.com`). Il `.htaccess` reindirizza già tutto su `https://menabreva.com`.
- Apri il sito, prova una pagina inesistente (deve comparire la pagina 404 del sito) e il vecchio indirizzo `/courses` (deve portare a `/corsi-kitesurf/`).
- Invia la sitemap in Google Search Console: `https://menabreva.com/sitemap.xml`.

## Cosa contiene il `.htaccess`

- Redirect HTTP → HTTPS e `www.menabreva.com` → `menabreva.com`
- URL puliti: `/faq` → `/faq/`, `/pagina/index.html` → `/pagina/`
- Redirect 301 dai vecchi URL del sito precedente (`/courses`, `/teacher`, `/accommodation`, `/camp`, `/contact`)
- Pagina 404 personalizzata (`/404.html`)
- Compressione gzip/brotli, cache di 1 anno per gli asset con hash in `/_astro/`, HTML sempre aggiornato
- Header di sicurezza di base

## Rigenerare la build

Nel repository sorgente (`Menabreva/Menabreva`), con Node 20+:

```bash
npm install
npm run release
```

`npm run release` compila il sito e copia il risultato qui, eliminando i file delle build precedenti.
Poi fai commit in questo repository e carica di nuovo su Hostinger.

Il dominio (`https://menabreva.com`) è impostato in `astro.config.mjs`; per un altro dominio: `SITE_URL=https://… npm run release`.
