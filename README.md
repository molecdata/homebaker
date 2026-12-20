# HomeBaker 0.5 — progetto gratuito

## Contenuto
- `index.html`: applicazione web responsive
- `manifest.json`: impostazioni installazione PWA
- `sw.js`: cache offline (service worker)
- `icon.svg`: icona

## Avvio locale
Apri un terminale nella cartella e avvia un server locale, ad esempio:
`python -m http.server 8000`
Poi visita `http://localhost:8000`.

## Pubblicazione gratuita
Carica i quattro file (più questo README, facoltativo) su un hosting statico che supporti HTTPS, ad esempio Cloudflare Pages tramite collegamento a un repository GitHub. Dopo la pubblicazione, apri l'indirizzo HTTPS dal telefono e usa "Aggiungi alla schermata Home" / "Installa app".

## Dati e limiti
I dati sono salvati in `localStorage` nel browser e dispositivo corrente. Non c'è sincronizzazione cloud né account utente. Esporta regolarmente il backup dalla sezione Backup. Il service worker rende disponibili offline le risorse dell'app dopo il primo caricamento online. Non cancellare i dati del browser senza prima esportare il backup.

## Nota
È un MVP dimostrativo da testare: prima di un utilizzo commerciale servono test più ampi, controlli di validazione, accessibilità, privacy policy e revisione della gestione dati.
