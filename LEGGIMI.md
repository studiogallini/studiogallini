# Sito Studio Gallini – guida alla pubblicazione

Sito statico costruito con Eleventy, pubblicato su Netlify, con pannello di modifica (Decap CMS) su `/admin`.

## Cosa c'è nel progetto

| Percorso | Contenuto |
| --- | --- |
| `src/index.njk` | Pagina principale (apertura, servizi, metodo, studio, contatti) |
| `src/privacy-policy.njk`, `src/cookie-policy.njk` | Pagine legali (mostrano i testi iubenda quando gli ID sono impostati) |
| `src/grazie.njk`, `src/404.njk` | Pagina dopo l'invio del modulo, pagina di errore |
| `src/_data/home.json` | Testi della pagina principale (modificabili dal pannello) |
| `src/_data/site.json` | Recapiti, orari, dati legali, ID iubenda (modificabili dal pannello) |
| `src/assets/` | Stile, font Outfit (ospitati sul sito, niente Google Fonts), logo, simbolo, foto caricate |
| `src/admin/` | Pannello di modifica |
| `netlify.toml` | Build, reindirizzamenti, intestazioni di sicurezza |

## 1. Mettere il progetto su GitHub

1. Crea un account gratuito su github.com (se non lo hai).
2. Crea un repository privato chiamato `studiogallini`.
3. Carica tutti i file di questa cartella (va bene anche il caricamento da browser: "Add file › Upload files"). Non servono `node_modules` e `_site`.
4. In `src/admin/config.yml` sostituisci `NOME-UTENTE-GITHUB` con il tuo nome utente GitHub.

## 2. Pubblicare su Netlify

1. Su netlify.com crea il sito con "Add new site › Import an existing project" e scegli il repository.
2. Netlify legge da solo `netlify.toml`: comando `npm run build`, cartella `_site`.
3. Annota il nome assegnato (es. `studiogallini.netlify.app`) e scrivilo al posto di `NOME-SITO` in `netlify.toml`.

## 3. Collegare il dominio Aruba (le email non cambiano)

1. In Netlify: "Domain management › Add a domain" → `www.studiogallini.it` (imposta www come dominio principale).
2. Nel pannello Aruba, gestione DNS di studiogallini.it:
   - record **CNAME** `www` → `NOME-SITO.netlify.app`
   - record **A** `@` (dominio senza www) → `75.2.60.5` (indirizzo del load balancer Netlify: verifica quello indicato da Netlify al momento della configurazione)
   - **non toccare i record MX** né quelli della posta: le caselle @studiogallini.it continuano a funzionare.
3. Il certificato HTTPS si attiva da solo in Netlify dopo la propagazione DNS (da pochi minuti a 24 ore).

## 4. Modulo contatti

Il modulo usa Netlify Forms (nessun servizio esterno). In Netlify: "Forms › Form notifications › Email notification" → inserisci `c.gallini@studiogallini.it`. Antispam: campo nascosto (honeypot) già attivo; in Netlify si può attivare anche il filtro spam.

## 5. Pannello di modifica (/admin)

L'accesso avviene con un account GitHub (Netlify Identity e Git Gateway non servono).

1. Su GitHub: "Settings › Developer settings › OAuth Apps › New OAuth App"
   - Homepage URL: `https://www.studiogallini.it`
   - Authorization callback URL: `https://api.netlify.com/auth/done`
2. Copia Client ID e Client Secret.
3. In Netlify: "Site configuration › Access & security › OAuth › Install provider" → GitHub, incolla Client ID e Secret.
4. Vai su `https://www.studiogallini.it/admin/` e accedi con GitHub.

Se un giorno la cliente vuole modificare da sola: crea per lei un account GitHub gratuito e aggiungilo come collaboratore del repository. Ogni modifica salvata ripubblica il sito in circa un minuto.

## 6. Privacy e cookie (iubenda)

1. La cliente attiva iubenda Essentials intestato allo studio e ti aggiunge come collaboratore.
2. Nella privacy policy indica: modulo di contatto (Netlify Forms), hosting Netlify, eventuali statistiche.
3. Copia **Site ID** e **Cookie Policy ID** dal pannello iubenda e inseriscili dal pannello del sito ("Dati dello studio › iubenda") oppure in `src/_data/site.json`.
4. Con gli ID impostati si attivano da soli il banner cookie, il link "Preferenze cookie" e i testi nelle pagine Privacy e Cookie policy. Confronta lo snippet generato da iubenda con quello in `src/_includes/base.njk` e aggiornalo se iubenda lo cambia.

## 7. Prima della messa online

- [ ] Sostituire i segnaposto tra parentesi quadre in `site.json` e `home.json`: P.IVA, PEC, orari, anni di attività
- [ ] Caricare la foto di Cristina dal pannello ("Lo studio › Foto")
- [ ] Confermare con la cliente i testi dei servizi
- [ ] Impostare gli ID iubenda
- [ ] Attivare la notifica email del modulo e fare un invio di prova
- [ ] Registrare il sito su Google Search Console e inviare `https://www.studiogallini.it/sitemap.xml`

## Lavorare in locale (facoltativo)

```
npm install
npm start
```
Il sito di prova si apre su http://localhost:8080.

### Provare il pannello di modifica in locale

In un secondo Terminale, nella stessa cartella:
```
npm run cms
```
Poi apri http://localhost:8080/admin/ e clicca "Accedi": in locale non serve GitHub e le modifiche vengono salvate direttamente nei file del progetto.
