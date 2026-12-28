# payflow-infra

Shared infrastructure and documentation for PayFlow, a mini wallet built as small microservices.
Users create accounts, send money to each other, and view their history and notifications.

## Architecture

```
                         payflow-ui (5173)
                                |
      +-----------+-------------+-------------+--------------+
      |           |             |             |              |
      v           v             v             v              v
    user       account       transfer      ledger      notification
   (8081)      (8082)         (8083)       (8084)        (8085)
      |           |             |             |              |
      v           v             v             v              v
  payflow_    payflow_      payflow_      payflow_       payflow_
    user      account       transfer       ledger      notification
      \___________\____________ | ____________/______________/
                                |
                         MongoDB (27017)
```

- The UI calls each service directly over REST.
- transfer-service is the only service that calls other services: account, ledger and notification.
- Those calls are synchronous REST calls made with `RestClient`.
- There is one MongoDB server. Each service has its own database and never reads another service's database.

## Ports

| Project                      | Port  | Database               |
|------------------------------|-------|------------------------|
| payflow-user-service         | 8081  | payflow_user           |
| payflow-account-service      | 8082  | payflow_account        |
| payflow-transfer-service     | 8083  | payflow_transfer       |
| payflow-ledger-service       | 8084  | payflow_ledger         |
| payflow-notification-service | 8085  | payflow_notification   |
| payflow-ui                   | 5173  | -                      |
| MongoDB                      | 27017 | -                      |

## Prerequisites

- JDK 21 or newer
- Maven 3.9 or newer
- Node.js 20.9 or newer
- MongoDB: either Docker (to use the compose file here) or a local install

## Startup order

### 1. MongoDB

With Docker, from this folder:

```
docker compose up -d
```

If MongoDB is already installed and running locally on port 27017, skip this step. Both cannot use the same port.

Stop it with `docker compose down`. The data is kept in a Docker volume. `docker compose down -v` also deletes the data.

### 2. Backend services

Run each one in its own terminal, from its own folder:

```
mvn spring-boot:run
```

Order:

1. payflow-user-service
2. payflow-account-service
3. payflow-ledger-service
4. payflow-notification-service
5. payflow-transfer-service

Any order works, because no service calls another while starting. A transfer needs account, ledger and notification to be running.

### 3. UI

From `payflow-ui`:

```
npm install
npm run dev
```

Open http://localhost:5173.

## Transfer flow

`POST /transfers` on transfer-service runs these steps one after another:

| Step | Action                                        | Call                                                              |
|------|-----------------------------------------------|-------------------------------------------------------------------|
| 1    | Get both accounts                             | `GET /accounts/{id}` on account-service, twice                    |
| 2    | Take the amount from the sender               | `POST /accounts/{id}/debit` on account-service                    |
| 3    | Give the amount to the receiver               | `POST /accounts/{id}/credit` on account-service                   |
| 4    | Save the transfer with status COMPLETED       | own database                                                      |
| 5    | Save one DEBIT and one CREDIT entry           | `POST /ledger-entries` on ledger-service, twice                   |
| 6    | Notify the sender, then the receiver          | `POST /notifications` on notification-service, twice              |

The caller gets a response only after all the steps finish.

If account-service returns 400 (insufficient balance) or 404 (account not found), transfer-service returns the same status and message to the caller.
