# GymTrackerAI

Sistema intelligente per il monitoraggio e la classificazione dell’attività fisica in tempo reale tramite sensori Bluetooth Low Energy (**SensorTile.Box PRO**), smartphone Android e **Intelligenza Artificiale**.

Progetto sviluppato nell'ambito del corso **Internet of Things / Web of Things (A.A. 2024–2025)** – Università del Salento (IDALab).

---

## Architettura del Sistema

L'ecosistema **GymTrackerAI** è organizzato in quattro moduli principali integrati tra loro:

```text
+-----------------------------------+
|      SensorTile.Box PRO (BLE)     |
|        & Smartphone Android       |
+-----------------+-----------------+
                  | Dati accelerometro (BLE)
                  v
+-----------------------------------+
|      Frontend Mobile (Android)    |
|     Kotlin • Jetpack Compose      |
|         ST BlueST SDK             |
+-----------------+-----------------+
                  | REST API + JWT (Retrofit)
                  v
+-----------------------------------+       HTTP (RestTemplate)       +-----------------------------------+
|       Backend (Spring Boot)       | ------------------------------> |   Servizio ML (Docker + Flask)    |
|   Java • Spring Security • JPA    | <------------------------------ |  Python • Scikit-Learn • ONNX     |
+-----------------+-----------------+     Classe esercizio predetta   +-----------------------------------+
                  |
                  v
+-----------------------------------+
|          Database MySQL           |
|   Utenti & Sessioni Allenamento   |
+-----------------------------------+
```

### Struttura della Repository

```text
GymTrackerAI-/
├── frontend/           # Applicazione mobile Android (Kotlin + Jetpack Compose)
├── backend/            # Server REST API e gestione persistenza (Java + Spring Boot)
├── machine_learning/   # Pipeline di training, modello ONNX e microservizio Flask/Docker
├── presentation/       # Sito web statico di presentazione del progetto (HTML5/CSS3/JS)
└── README.md           # Documentazione generale del progetto
```

---

## 1. Frontend Mobile (`frontend/`)

Applicazione Android nativa progettata per acquisire i dati inerziali dal sensore **SensorTile.Box PRO** tramite BLE, gestire le sessioni di allenamento in tempo reale e visualizzare i report dell'utente.

### Stack Tecnologico
* **Linguaggio:** Kotlin
* **UI Framework:** Jetpack Compose (interfaccia responsiva in stile Fitness App)
* **Connettività BLE:** ST BlueST SDK (scansione, connessione e streaming dati da SensorTile.Box PRO)
* **Architettura & Stato:** MVVM (`ViewModel` + `State`), Navigation Component
* **Networking & Sicurezza:** Retrofit per le chiamate REST al backend, `SharedPreferences` per la persistenza del token JWT

### Schermate Principali
* **`HomeScreen`**: schermata iniziale con video in loop, accesso rapido a login/registrazione e informazioni sull'app.
* **`LoginScreen`**: autenticazione utente, registrazione e recupero password.
* **`BLEScanScreen`**: ricerca e pairing con il dispositivo SensorTile.Box PRO.
* **`WorkoutScreen`**: gestione della sessione di allenamento attiva con timer, conteggio ripetizioni e invio dati per il riconoscimento dell'esercizio.
* **`ReportScreen`**: riepilogo dettagliato al termine dell'allenamento (durata, esercizi riconosciuti, ripetizioni).
* **`HistoryActivityScreen`**: consultazione dello storico completo degli allenamenti salvati.

### Manager & Utility
* `BleSessionManager`: gestione connessione e pacchetti BLE.
* `TrainingSessionManager`: coordinamento stato della sessione di allenamento.
* `TokenManager`: salvataggio e recupero del token JWT.
* `NavigationUtils` & `Validators`: gestione navigazione e validazione input utente.

---

## 2. Backend (`backend/`)

Servizio centrale realizzato in **Java con Spring Boot** che espone le API REST per l'app mobile, gestisce l'autenticazione, salva i dati su database relazionale e orchestra le richieste di inferenza verso il microservizio di Machine Learning.

### Stack Tecnologico
* **Framework:** Spring Boot
* **Database & ORM:** MySQL, Spring Data JPA
* **Sicurezza:** Spring Security con autenticazione stateless tramite **JWT** (Access Token)
* **Integrazione ML:** `RestTemplate` per comunicazione HTTP con il servizio Flask containerizzato

### Struttura del Modulo
```text
backend/
└── src/main/java/.../
    ├── controller/     # Controller REST per autenticazione e gestione workout
    ├── service/        # Logica di business e comunicazione con il servizio ML
    ├── repository/     # Interfacce Spring Data JPA per accesso a MySQL
    ├── entity/         # Entità JPA mappate sul database
    └── security/       # Filtro JWT, AuthenticationManager ed ExceptionHandler
```

### Funzionalità ed Endpoint Principali
* Gestione completa account (registrazione, login, recupero password con JWT).
* Salvataggio delle sessioni di allenamento aggregate (una per esercizio/giorno).
* Recupero dello storico allenamenti per utente ed eliminazione delle sessioni di una data specifica.

| Metodo | Endpoint | Descrizione |
| :--- | :--- | :--- |
| `POST` | `/api/v1/registration` | Registrazione di un nuovo utente |
| `POST` | `/api/v1/login` | Autenticazione utente e rilascio token JWT |
| `POST` | `/api/v1/workouts` | Salvataggio di una nuova sessione di allenamento |
| `GET` | `/api/v1/workouts/{userId}` | Recupero dello storico allenamenti dell'utente |
| `DELETE` | `/api/v1/workouts/{userId}/{date}` | Eliminazione delle sessioni di una data specifica |

---

## 3. Machine Learning (`machine_learning/`)

Modulo dedicato al preprocessing dei segnali accelerometrici, all'addestramento del classificatore e all'esposizione del modello tramite microservizio Docker.

### Esercizi Riconosciuti
Il modello classifica **3 esercizi fisici** a partire dai dati dell'accelerometro:
1. **Plank**
2. **JumpingJack**
3. **SquatJack**

### Stack Tecnologico e Struttura
* **Linguaggio & Librerie:** Python (`pandas`, `numpy`, `scikit-learn`, `onnx`, `flask`)
* **Deployment:** Container Docker con server Flask in ascolto sulla porta **`5000`**

```text
machine_learning/
├── dataset/            # File CSV grezzi suddivisi per classe di esercizio
├── preprocessing.py    # Normalizzazione e bilanciamento del dataset
├── random_forest.py    # Addestramento Random Forest ed esportazione in formato ONNX
└── random_forest.onnx  # Modello finale ottimizzato per l'inferenza
```

---

## 4. Sito di Presentazione (`presentation/`)

Sito web statico responsivo realizzato per presentare l'intero ecosistema **GymTrackerAI**, le sue funzionalità e la demo video del sistema.

### Stack Tecnologico e Struttura
* **Tecnologie:** HTML5, CSS3, JavaScript
* **Struttura:**
  * `index.html`: struttura e contenuti della pagina
  * `style.css`: foglio di stile responsivo
  * `assets/`: immagini, icone e risorse grafiche

### Sezioni del Sito
* **Introduzione al progetto** e panoramica dell'architettura IoT/AI
* **Funzionalità dell'app** mobile e riconoscimento esercizi
* **Galleria** delle schermate e dell'hardware utilizzato
* **Demo Video** collegata tramite Google Drive
* **Team & Contatti** (foto, indirizzi email e profili GitHub)

---

## Avvio Rapido

1. **Servizio Machine Learning (`machine_learning/`):**
   Avviare il container Docker del servizio Flask sulla porta `5000` per abilitare le predizioni del modello `random_forest.onnx`.
2. **Database & Backend (`backend/`):**
   Configurare un'istanza **MySQL** attiva, aggiornare le credenziali e la porta del servizio ML in `application.properties` / `application.yml`, quindi avviare l'applicazione Spring Boot.
3. **App Android (`frontend/`):**
   Aprire la cartella `frontend/` in **Android Studio**, impostare l'indirizzo IP del backend nella configurazione Retrofit, compilare su smartphone Android ed effettuare il pairing BLE con **SensorTile.Box PRO**.
4. **Sito Web (`presentation/`):**
   Aprire `presentation/index.html` direttamente in un browser web o tramite un server statico locale.
