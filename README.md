# Bookmarks X

Salva una copia locale dei segnalibri del tuo account X in SQLite e Markdown, con analisi facoltativa tramite Antigravity e notifiche Telegram opzionali. Questa edizione non pubblica segnalibri su GitHub e non contiene un archivio precompilato.

## Installazione su macOS

1. Clona questo repository, entra nella sua cartella e lancia `./setup.sh`. Crea l'ambiente Python e un nuovo `.env` senza sovrascriverne uno esistente. Usa una versione di Python compatibile con le dipendenze in `requirements.txt` (test di questo snapshot: Python 3.15.2).
2. Accedi al **tuo** account su X nel browser locale. Safari è predefinito; per scegliere un altro browser imposta `X_COOKIE_SOURCE` nel tuo `.env`. La lettura della sessione può richiedere i normali permessi del tuo sistema. L'integrazione usa l'interfaccia web di X, non un'API garantita: può richiedere aggiornamenti se X cambia.
3. Per l'analisi predefinita, installa la CLI Antigravity (`agy`), accedi al **tuo** account Google e verifica `agy usage`. Se `agy` non è nel PATH del servizio, imposta `ANTIGRAVITY_BIN` con il suo percorso assoluto. Puoi cambiare `ANTIGRAVITY_MODEL` con un modello disponibile al tuo account. Crediti extra Google disattivati; nessun fallback automatico. I backend alternativi in `config/config.yaml` si usano solo esplicitamente.
4. Telegram parte **spento**. Per attivarlo, crea un bot con BotFather, avvia una chat con il bot, poi imposta nel tuo `.env` `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `TELEGRAM_ENABLED=true` e `TELEGRAM_NOTIFY=true`. La destinazione riceverà contenuti dei segnalibri: controllala prima di attivare il monitoraggio.

```sh
.venv/bin/python main.py --help
.venv/bin/python -m unittest discover -s tests
.venv/bin/python main.py sync
.venv/bin/python main.py watch --interval 300
```

I primi due comandi sono controlli locali; `sync` e `watch` leggono l'account X e, se configurati, chiamano il motore e Telegram. `sync --all` recupera lo storico completo. `queue` mostra solo i conteggi della coda. Il mirror può rimuovere dalla **copia locale** segnalibri che non sono più presenti su X: fai un backup prima di provarlo.

Per avviare il monitoraggio dopo l'accesso a macOS, usa `.venv/bin/python install-service.py --install`; verifica con `--status` e rimuovi con `--uninstall`. Prova prima l'avvio da terminale. Per vedere la vista web, lancia `.venv/bin/python main.py build-site` e poi `.venv/bin/python -m http.server 8765 --bind 127.0.0.1 --directory docs`; apri `http://127.0.0.1:8765/` sullo stesso Mac.

## Dati e installazione assistita

`.env`, `cookies.json`, `data/`, `logs/` e la vista web generata in `docs/` restano fuori da Git. Non condividerli. Per un'IA: «Clona il repository, leggi il README, esegui setup e test locali. Fermati prima di autenticazione, sync, Telegram o installazione del servizio. Chiedimi di configurare i miei account senza incollare credenziali in chat».
