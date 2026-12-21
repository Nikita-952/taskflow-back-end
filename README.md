# TaskFlow – Back-end

**TaskFlow** è un'applicazione web per organizzare **attività, progetti e abitudini** in un unico posto.

Questo repository contiene il **back-end**: un'API REST in **Java Spring Boot** con database **PostgreSQL** e autenticazione **JWT**.
Il front-end in React è qui: 👉 [taskflow-frontend](https://github.com/Nikita-952/taskflow-frontend)

---

## Funzionalità

- **Registrazione e login** degli utenti, con password protette e token **JWT**
- Endpoint protetti con **Spring Security**: ogni utente vede solo i propri dati
- **CRUD** completo per attività, progetti e abitudini
- **Validazione** dei dati in ingresso tramite DTO
- **Gestione centralizzata degli errori** con risposte chiare (400, 401, 404)

## Tecnologie

| Ambito | Strumenti |
|---|---|
| Linguaggio | Java 17 |
| Framework | Spring Boot 3 (Web, Data JPA, Security, Validation) |
| Database | PostgreSQL |
| Autenticazione | JWT (jjwt) |
| Altro | Lombok, Maven |

## Endpoint principali

| Risorsa | Endpoint | Descrizione |
|---|---|---|
| Auth | `POST /auth/register` · `POST /auth/login` | Registrazione e login (restituisce il token) |
| Utenti | `GET /users/me` | Dati dell'utente autenticato |
| Tasks | `/tasks` | Creazione, lettura, modifica ed eliminazione delle attività |
| Progetti | `/projects` | Gestione dei progetti e delle loro attività |
| Abitudini | `/habits` | Gestione delle abitudini e dei giorni completati |

Tutti gli endpoint, tranne quelli di `/auth`, richiedono l'header `Authorization: Bearer <token>`.

## Struttura del progetto

```
src/main/java/nikita/ivanov/taskflow_back_end/
├── users/        # Entità utente, DTO, repository, service e controller
├── tasks/        # Attività
├── projects/     # Progetti
├── habits/       # Abitudini
├── security/     # Configurazione Spring Security, filtro e strumenti JWT
└── exceptions/   # Eccezioni personalizzate e gestore globale degli errori
```

Ogni modulo segue l'architettura a livelli **Controller → Service → Repository**.

## Avvio in locale

Requisiti: **Java 17** e un database **PostgreSQL**.

1. Clona il repository:
   ```bash
   git clone https://github.com/Nikita-952/taskflow-back-end.git
   cd taskflow-back-end
   ```
2. Crea un file `env.properties` nella cartella principale (è escluso da Git) con i tuoi dati:
   ```properties
   PG_URL=jdbc:postgresql://localhost:5432/taskflow
   PG_USERNAME=il_tuo_utente
   PG_PASSWORD=la_tua_password
   JWT_SECRET=una_chiave_segreta_lunga
   SERVER_PORT=8080
   ```
3. Avvia l'applicazione:
   ```bash
   ./mvnw spring-boot:run
   ```

## Autore

**Nikita Ivanov** – Full Stack Web Developer
Progetto personale realizzato al termine del corso Full Stack Web Development di **Epicode** (2024).
