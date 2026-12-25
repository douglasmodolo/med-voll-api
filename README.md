# med-voll-api

REST API for registering and listing doctors, built with Spring Boot. This is a study project based on
Alura's course "Spring Boot 3: desenvolva uma API Rest em Java".

## Stack

- Java 25
- Spring Boot 4.2.1 (Spring Web MVC, Spring Data JPA, Bean Validation)
- MySQL
- Flyway
- Lombok
- Maven (wrapper included)

## Running locally

Requires JDK 25 and a MySQL server on `localhost:3306`.

1. Create the database:

   ```sql
   CREATE DATABASE vollmed_api;
   ```

2. Set the database credentials as environment variables:

   | Variable      | Description    |
   |---------------|----------------|
   | `DB_USERNAME` | MySQL user     |
   | `DB_PASSWORD` | MySQL password |

   Linux/macOS:

   ```bash
   export DB_USERNAME=your_user
   export DB_PASSWORD=your_password
   ```

   Windows (PowerShell):

   ```powershell
   $env:DB_USERNAME = "your_user"
   $env:DB_PASSWORD = "your_password"
   ```

3. Start the application:

   ```bash
   ./mvnw spring-boot:run      # Linux/macOS
   .\mvnw.cmd spring-boot:run  # Windows
   ```

Flyway applies the migrations on startup. The API runs at `http://localhost:8080`.

To run the tests, use `./mvnw test` (`.\mvnw.cmd test` on Windows). They need the same database
and environment variables.

## Endpoints

| Method | Path       | Description        |
|--------|------------|--------------------|
| POST   | `/medicos` | Registers a doctor |
| GET    | `/medicos` | Lists all doctors  |

### `POST /medicos`

```json
{
  "nome": "Ana Souza",
  "email": "ana.souza@example.com",
  "telefone": "11999999999",
  "crm": "123456",
  "especialidade": "CARDIOLOGIA",
  "endereco": {
    "logradouro": "Rua Exemplo",
    "bairro": "Centro",
    "cep": "01001000",
    "cidade": "São Paulo",
    "uf": "SP",
    "numero": "100",
    "complemento": "Sala 1"
  }
}
```

- `email`: required, must be a valid email address
- `crm`: 4 to 6 digits
- `cep`: 8 digits
- `uf`: 2 uppercase letters
- `especialidade`: `ORTOPEDIA`, `CARDIOLOGIA`, `GINECOLOGIA` or `DERMATOLOGIA`
- `numero` and `complemento` are optional

### `GET /medicos`

Returns the name, email, CRM and specialty of each doctor:

```json
[
  {
    "nome": "Ana Souza",
    "email": "ana.souza@example.com",
    "crm": "123456",
    "especialidade": "CARDIOLOGIA"
  }
]
```
