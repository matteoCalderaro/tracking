# Pagine di prova per Google Tag Manager

La [landing](https://matteocalderaro.github.io/tracking/index.html) e la [pagina di conferma](https://matteocalderaro.github.io/tracking/thank-you.html) caricano il contenitore web `GTM-W3FN9J3S` tramite **Stape Custom Loader** sul dominio `omtwbnzw.eut.stape.net`.

In entrambi i file i commenti `Stape Custom Loader` delimitano lo script nella sezione `<head>` e il blocco `<noscript>` nel `<body>`. Se rigeneri il loader in Stape, aggiorna entrambi i blocchi in tutte e due le pagine.

## Dal modulo al Lead

Quando premi **Invia**, `index.html` salva nome ed email nella `sessionStorage` della scheda e apre `thank-you.html`. La pagina di conferma trasferisce i dati in `dataLayer` sotto la chiave `gtm_user_data` e li rimuove dalla memoria di sessione. I dati del modulo restano fuori dall’URL.

## Eventi dei Data Tag

| Evento | Quando GTM valuta il tag | Pagina |
|---|---|---|
| `page_view` | Evento `iubenda_gtm_consent_event` | Entrambe |
| `generate_lead` | DOM pronto sulla pagina di conferma | `thank-you.html` |
| `btn-cta` | Clic sul pulsante CTA | `index.html` |
| `video_start` | Avvio della riproduzione | `index.html` |
| `time_on_page_30s` | Scadenza del timer di 30 secondi | `index.html` |

L’attivazione dipende anche dai consensi richiesti dal tag. Per la deduplicazione tra Meta Pixel e Conversions API, il tag browser e il Data Tag usano la variabile GTM `Unique Event ID`.

## Pubblicazione e verifica

GitHub Pages pubblica dalla radice del branch `main`. Per verificare gli eventi, apri **Anteprima** nel contenitore web e inserisci `https://matteocalderaro.github.io/tracking/index.html`.

In Tag Assistant seleziona un evento e confronta le schede **Consenso** e **Tag**. In Chrome DevTools apri **Network** e filtra per `stape.net` per distinguere il caricamento dello script dalla richiesta `/data` con `event=page_view`.
