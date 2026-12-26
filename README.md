# med-voll-api

REST API for registering, listing, updating and deactivating doctors and patients, built with
Spring Boot. This is a study project based on Alura's courses "Spring Boot 3: desenvolva uma API
Rest em Java" and "Spring Boot 3: aplique boas práticas e proteja uma API Rest".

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

| Method | Path              | Description                      |
|--------|-------------------|----------------------------------|
| POST   | `/medicos`        | Registers a doctor               |
| GET    | `/medicos`        | Lists active doctors, paginated  |
| GET    | `/medicos/{id}`   | Returns the details of a doctor  |
| PUT    | `/medicos/{id}`   | Updates a doctor                 |
| DELETE | `/medicos/{id}`   | Deactivates a doctor             |
| POST   | `/pacientes`      | Registers a patient              |
| GET    | `/pacientes`      | Lists active patients, paginated |
| PUT    | `/pacientes`      | Updates a patient                |
| DELETE | `/pacientes/{id}` | Deactivates a patient            |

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

Returns `201 Created` with the doctor's details in the body and the URL of the new doctor in the
`Location` header.

### `GET /medicos`

Returns a page with the id, name, email, CRM and specialty of each active doctor.

| Parameter | Default | Description                                        |
|-----------|---------|----------------------------------------------------|
| `page`    | `0`     | Page number, starting at 0                         |
| `size`    | `10`    | Number of doctors per page                         |
| `sort`    | `nome`  | Sort field and optional direction, e.g. `crm,desc` |

Example: `GET /medicos?page=1&size=5&sort=crm,desc`

Main fields of the response:

```json
{
  "content": [
    {
      "id": 1,
      "nome": "Ana Souza",
      "email": "ana.souza@example.com",
      "crm": "123456",
      "especialidade": "CARDIOLOGIA"
    }
  ],
  "number": 0,
  "size": 10,
  "totalElements": 1,
  "totalPages": 1
}
```

### `GET /medicos/{id}`

Returns the id, name, email, CRM, phone number, specialty and address of a doctor, including
inactive ones.

### `PUT /medicos/{id}`

Updates the name, phone number and address of a doctor. Fields that are not sent keep their
current value. Returns the updated details.

```json
{
  "id": 1,
  "telefone": "11988888888",
  "endereco": {
    "cidade": "Campinas"
  }
}
```

- `id`: required, must match the id in the URL

### `DELETE /medicos/{id}`

Marks the doctor as inactive. The record stays in the database but is no longer returned by
`GET /medicos`. Returns `204 No Content`.

### `POST /pacientes`

```json
{
  "nome": "Carlos Lima",
  "email": "carlos.lima@example.com",
  "telefone": "11977777777",
  "cpf": "123.456.789-00",
  "endereco": {
    "logradouro": "Rua Exemplo",
    "bairro": "Centro",
    "cep": "01001000",
    "cidade": "São Paulo",
    "uf": "SP"
  }
}
```

- `cpf`: digits with punctuation, as in `123.456.789-00`
- The email and address rules are the same as in `POST /medicos`

### `GET /pacientes`

Returns a page with the id, name, email and CPF of each active patient. It accepts the same
`page`, `size` and `sort` parameters as `GET /medicos`, with the same defaults.

### `PUT /pacientes`

Updates the name, phone number and address of a patient. The patient is identified by the `id` in
the body, which is required. Fields that are not sent keep their current value.

```json
{
  "id": 1,
  "telefone": "11966666666"
}
```

### `DELETE /pacientes/{id}`

Marks the patient as inactive. The record stays in the database but is no longer returned by
`GET /pacientes`.

## Error responses

| Status | When                                | Body                           |
|--------|-------------------------------------|--------------------------------|
| `400`  | A field in the request is not valid | List of the fields with errors |
| `404`  | The doctor or patient id is unknown | Empty                          |

Example of a `400` body:

```json
[
  {
    "campo": "email",
    "mensagem": "must not be blank"
  }
]
```

## Technical decisions

- **Doctor details are returned as a DTO, not as the JPA entity.** Returning the entity is not
  safe, because everything in it could end up in the response. With a DTO, the API controls exactly
  which fields are returned.
