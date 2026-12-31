# Pubblicare FLAP MAG con GitHub Pages e www.flapmag.com

Questa cartella contiene una landing page statica: `index.html`, `assets/`, `CNAME` e la preview animata. Non richiede installazione di pacchetti o un server applicativo.

## 1. Crea il repository

1. Accedi a GitHub e crea un repository, ad esempio `flapmag-website`.
2. Per GitHub Free, il repository deve essere pubblico per usare GitHub Pages. I piani che supportano Pages da repository privati possono mantenerlo privato.
3. Carica nella **radice** del repository tutti i file di questa cartella, mantenendo la cartella `assets/` allo stesso livello di `index.html`.

## 2. Attiva Pages

1. Apri **Settings → Pages** nel repository.
2. In **Build and deployment**, scegli **Deploy from a branch**.
3. Seleziona il branch `main` e la cartella `/ (root)`, poi salva.
4. In **Custom domain**, inserisci `www.flapmag.com` e salva. Il file `CNAME` incluso nella cartella contiene già questo nome.

## 3. Collega il dominio

Prima di cambiare il DNS, aggiungi il dominio in GitHub Pages e, se GitHub lo propone, verifica la proprietà del dominio nelle impostazioni dell’account o dell’organizzazione.

Nel pannello DNS del provider che gestisce `flapmag.com`, crea:

| Tipo | Nome/Host | Valore |
|---|---|---|
| CNAME | `www` | `<nome-utente-o-organizzazione>.github.io` |

Sostituisci il valore con il dominio GitHub Pages del tuo account o della tua organizzazione. Il record deve puntare a `*.github.io`, senza aggiungere il nome del repository.

Se vuoi che anche `flapmag.com` senza `www` apra il sito, configura il dominio principale in GitHub Pages con i record A indicati dalla documentazione GitHub, oppure imposta presso il provider DNS un reindirizzamento da `flapmag.com` a `www.flapmag.com`.

**Non rimuovere i record MX, SPF, DKIM o DMARC già presenti:** servono alla posta `info@flapmag.com`. Il record CNAME per `www` è separato dai record di posta.

## 4. Controlla HTTPS

Dopo la propagazione DNS, torna in **Settings → Pages** e verifica il dominio. Quando l’opzione è disponibile, attiva **Enforce HTTPS**. La propagazione può richiedere fino a 24 ore.

## Note sulla pagina

- Il pulsante «Scrivimi» apre un messaggio verso `info@flapmag.com` usando l’app di posta del visitatore.
- L’animazione parte una volta quando entra nell’area visibile, si ferma sul punteggio e offre «Rivedi animazione». Con la preferenza di sistema per il movimento ridotto, la pagina mostra direttamente il risultato finale.
- Per cambiare la mail, modifica il collegamento `mailto:` in `index.html`.
- Le immagini sono locali in `assets/`; non servono dipendenze esterne.

## Documentazione ufficiale

- GitHub Pages e domini personalizzati: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
- Configurare una sorgente di pubblicazione: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site


Il pacchetto contiene anche `index-light.html`, la versione chiara precedente. Per pubblicarla come pagina iniziale, rinominala in `index.html` prima del push.
