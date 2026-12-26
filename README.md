<div align="center">

# Compilatore Referti FITeT

<img src="https://raw.githubusercontent.com/lucianobalzano007/web_gestionale_affitto/refs/heads/main/static/icons.ico" width="80">

Applicazione web per la gestione degli affitti, sviluppata con l'obiettivo di semplificare e centralizzare le principali attività legate alla gestione degli immobili e delle locazioni.

![Static Badge](https://img.shields.io/badge/Docker-6172FF?style=for-the-badge&logo=docker&logoColor=6172FF&labelColor=white&color=6172FF)
![Static Badge](https://img.shields.io/badge/python-3776ab?style=for-the-badge&logo=python&logoColor=3776ab&labelColor=white)
![Static Badge](https://img.shields.io/badge/bootstrap-6f42c1?style=for-the-badge&logo=Bootstrap&logoColor=6f42c1&labelColor=white)
![Static Badge](https://img.shields.io/badge/jinja-7e0c1b?style=for-the-badge&logo=jinja&logoColor=7e0c1b&labelColor=white)
![Static Badge](https://img.shields.io/badge/flask-3babc3?style=for-the-badge&logo=flask&logoColor=3babc3&labelColor=white)

![Docker Pulls](https://img.shields.io/docker/pulls/lucianobalzano/web_gestionale_affitto?style=for-the-badge&logo=docker&logoColor=6172FF&labelColor=white&color=6172FF)
![GitHub Release](https://img.shields.io/github/v/release/lucianobalzano007/web_gestionale_affitto?style=for-the-badge&logo=github&logoColor=181717&labelColor=white&color=181717)
![Static Badge](https://img.shields.io/badge/MIT-yellow?style=for-the-badge&logo=KeeWeb&logoColor=yellow&label=LICENSE&labelColor=white)

</div>

## 📋 Indice
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Compilatore Referti FITeT](#compilatore-referti-fitet)
  - [📋 Indice](#-indice)
  - [📌 Descrizione](#-descrizione)
  - [✨ Funzionalità](#-funzionalità)
    - [Contratti di locazione](#contratti-di-locazione)
    - [Ricevute d'affitto](#ricevute-daffitto)
    - [Bot Telegram](#bot-telegram)
    - [Importazione ed esportazione](#importazione-ed-esportazione)
  - [🏠 Architettura](#-architettura)
  - [🚀 Installazione](#-installazione)
    - [Configurazione delle variabili d'ambiente](#configurazione-delle-variabili-dambiente)
    - [Esecuzione di docker-compose](#esecuzione-di-docker-compose)
  - [🛠️ Tecnologie](#️-tecnologie)
  - [🤖 Bot Telegram](#-bot-telegram)
    - [Configurazione](#configurazione)
    - [Comandi disponibili](#comandi-disponibili)
  - [📂 Struttura del progetto](#-struttura-del-progetto)
  - [💡 Obiettivo del progetto](#-obiettivo-del-progetto)
  - [🔧 Sviluppi futuri](#-sviluppi-futuri)
  - [🤝 Contributi](#-contributi)
  - [👥 Contributors](#-contributors)
  - [👨‍💻 Autore](#-autore)
  - [📄 Licenza](#-licenza)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## 📌 Descrizione

**Web Gestionale Affitto** è sviluppata con **Flask**, **MongoDB** e deployata su **Docker**

Il gestionale consente di registrare e amministrare i contratti, generare ricevute in formato PDF, consultare lo storico dei pagamenti e importare o esportare i dati in formato CSV.

## ✨ Funzionalità

### Contratti di locazione

- Inserimento di nuovi contratti
- Visualizzazione dell'elenco dei contratti
- Modifica dei dati contrattuali
- Archiviazione e ripristino dei contratti
- Eliminazione del contratto e delle ricevute collegate
- Gestione dei dati di locatore, conduttore e immobile

### Ricevute d'affitto

- Creazione di ricevute associate a uno specifico contratto
- Calcolo automatico dell'imponibile, dell'IVA e del totale
- Numerazione progressiva per contratto
- Generazione di ricevute PDF in formato A5
- Produzione della copia per il conduttore e della copia per il locatore
- Visualizzazione e filtro delle ricevute per anno
- Modifica, ristampa ed eliminazione delle ricevute

### Bot Telegram

- Attivazione e disattivazione delle notifiche
- Notifica della creazione di una ricevuta
- Consultazione delle ricevute per anno
- Visualizzazione di numero, periodo, totale e stato di pagamento

### Importazione ed esportazione

- Esportazione dei contratti e delle ricevute in file CSV
- Download dei CSV all'interno di un archivio ZIP
- Importazione dei dati da file CSV
- Verifica della struttura e delle intestazioni dei file importati


> Le funzionalità disponibili dipendono dalla versione corrente dell'applicazione.

## 🏠 Architettura

Il progetto utilizza due processi applicativi nello stesso container:

1. `application.py` avvia l'applicazione Flask tramite Waitress sulla porta `5000`.
2. `bot.py` avvia il bot Telegram in modalità polling.
3. `entrypoint.sh` avvia entrambi i processi e resta in attesa della loro terminazione.
4. MongoDB viene eseguito come servizio separato tramite Docker Compose.

## 🚀 Installazione

### Configurazione delle variabili d'ambiente

L'applicazione utilizza le seguenti variabili d'ambiente:

| Variabile | Descrizione | Esempio |
| --- | --- | --- |
| `MONGO_INITDB_ROOT_USERNAME` | Utente amministratore MongoDB | `gestionale_user` |
| `MONGO_INITDB_ROOT_PASSWORD` | Password MongoDB | `password_lunga_e_casuale` |
| `MONGO_HOST_NAME` | Host del servizio MongoDB | `mongo_web_gestionale_affitto` |
| `MONGO_PORT` | Porta MongoDB | `27017` |
| `SECRET_KEY_SESSION` | Chiave usata da Flask per firmare la sessione | valore casuale sicuro |
| `BOT_TOKEN` | Token del bot Telegram | token fornito da BotFather |

Puoi generare una chiave sicura con:

```bash
python -c 'import secrets; print(secrets.token_hex())'
```

### Esecuzione di docker-compose

Installa Docker seguendo la seguente [Documentazione](https://docs.docker.com/engine/install/)

Esegui il seguente file compose

```yaml
services:
  web:
      image: lucianobalzano/web_gestionale_affitto
      environment:
          MONGO_INITDB_ROOT_USERNAME: example
          MONGO_INITDB_ROOT_PASSWORD: example
          MONGO_HOST_NAME: mongo_web_gestionale_affitto
          MONGO_PORT: 27017 
          SECRET_KEY_SESSION: b'YOUR_SECRET_KEY'
          BOT_TOKEN: TOKEN_BOT_TELEGRAM
      ports:
        - "5000:5000"
      depends_on:
        - mongo
  
  mongo:
    image: mongo
    hostname: mongo_web_gestionale_affitto
    environment:
      MONGO_INITDB_ROOT_USERNAME: example
      MONGO_INITDB_ROOT_PASSWORD: example
    ports:
      - "27017:27017"
    volumes:
      - ./mongo_data:/data/db
```


## 🛠️ Tecnologie

- **Python**
- **Flask** per l'applicazione web
- **MongoDB** per la persistenza dei dati
- **PyMongo** per l'accesso al database
- **Pandas** per l'importazione dei file CSV
- **ReportLab** per la generazione delle ricevute PDF
- **python-telegram-bot** per la gestione delle notifiche tramite bot telegram
- **Docker** e **Docker Compose** per l'esecuzione dei servizi

## 🤖 Bot Telegram

Il bot viene avviato solo se il container esegue `entrypoint.sh` o se `bot.py` viene lanciato manualmente.

### Configurazione

1. Crea un bot tramite Telegram [@BotFather](https://t.me/botfather).
2. Salva il token nella variabile `BOT_TOKEN`.
3. Inserisci nel contratto lo username Telegram del conduttore, senza duplicarlo su contratti diversi.
4. Chiedi al conduttore di eseguire `/start` nel bot per associare il relativo `chat_id`.

### Comandi disponibili

| Comando | Funzione |
| --- | --- |
| `/start` | Associa la chat al contratto e attiva le notifiche |
| `/ricevute` | Richiede l'anno e mostra le ricevute disponibili |
| `/disablenotify` | Disattiva le notifiche |
| `/activatenotify` | Riattiva le notifiche |
| `/annulla` | Annulla la ricerca delle ricevute |


## 📂 Struttura del progetto

```text
.
├── application.py            # Applicazione Flask e route HTTP
├── bot.py                    # Bot Telegram e relativi comandi
├── api_telegram.py           # Invio delle notifiche tramite Telegram Bot API
├── contratto.py              # Modello e operazioni sui contratti
├── ricevuta.py               # Modello, calcoli e operazioni sulle ricevute
├── user.py                   # Gestione utente e autenticazione
├── crypto.py                 # Password hashing e verifica Werkzeug
├── db_manager.py             # Connessione e operazioni MongoDB
├── data_manager.py           # Formattazione ed estrazione delle date
├── file_manager.py           # Import/export CSV e generazione PDF
├── ric_create.py             # Layout ReportLab delle ricevute A5
├── finicial.py               # Calcoli IVA e importi in lettere
├── entrypoint.sh             # Avvio coordinato di applicazione e bot
├── requirements.txt          # Dipendenze Python
├── compose.yml               # Servizi applicazione e MongoDB
├── policies.json             # Eccezioni versionate per Docker Scout
├── THIRD_PARTY_LICENSES.md   # Licenze dei componenti di terze parti
├── templates/                # Template HTML Flask
├── static/                   # CSS, JavaScript, immagini e icone
└── mongo_data/               # Persistenza locale MongoDB, non versionare
```

## 💡 Obiettivo del progetto

L'obiettivo di **Web Gestionale Affitto** è realizzare uno strumento intuitivo per organizzare le informazioni relative alla gestione degli affitti, riducendo la necessità di utilizzare strumenti separati per immobili e pagamenti.

## 🔧 Sviluppi futuri

Possibili miglioramenti:

- Dashboard con statistiche avanzate
- Gestione automatica delle scadenze
- Notifiche per pagamenti e contratti
- Esportazione dei dati
- Generazione di report
- Miglioramento dell'esperienza mobile
- Sistema di autenticazione e gestione utenti
- Backup dei dati

## 🤝 Contributi

Contributi, suggerimenti e segnalazioni sono benvenuti.

Per proporre una modifica:

1. Esegui il fork della repository
2. Crea un nuovo branch
3. Effettua le modifiche
4. Esegui il commit
5. Apri una Pull Request

## 👥 Contributors

Grazie a tutte le persone che hanno contribuito a far crescere questo progetto!

<a href="https://github.com/lucianobalzano007/web_gestionale_affitto/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=lucianobalzano007/web_gestionale_affitto" />
</a>


## 👨‍💻 Autore

**Luciano Balzano**

GitHub: https://github.com/lucianobalzano007

## 📄 Licenza

Questo progetto è distribuito sotto licenza MIT.

Consulta il file [LICENSE](https://github.com/lucianobalzano007/web_gestionale_affitto/blob/main/LICENSE) per i termini applicabili al codice del progetto e [THIRD_PARTY_LICENSES.md](https://github.com/lucianobalzano007/web_gestionale_affitto/blob/main/THIRD_PARTY_LICENSES.md) per le licenze dei componenti di terze parti utilizzati o distribuiti con l'applicazione.

---

⭐ Se il progetto ti è stato utile, lascia una **Star** alla repository!
