# Book CRUD REST API with Validation and Global Error Handling

A Spring Boot REST API that provides full CRUD (Create, Read, Update, Delete) operations for a `Book` entity. Data is persisted with Spring Data JPA in a file-based H2 database, so books are still there after the application restarts. Request bodies are validated with Bean Validation, and all errors are returned in one consistent JSON format by a `@ControllerAdvice` class.

## Tech Stack
- Java 17
- Spring Boot 3.5.0 (Spring Web, Spring Data JPA, Validation)
- H2 database (file-based, configured in `application.yml`)
- Maven (Maven Wrapper included)

## Project Structure
```
book-crud/
├── pom.xml
├── mvnw / mvnw.cmd
├── postman/book-crud.postman_collection.json
└── src/main/java/com/skillpilot/bookcrud/
    ├── BookCrudApplication.java        (entry point)
    ├── model/Book.java                 (JPA entity, annotated with @Entity)
    ├── dto/BookRequest.java            (request DTO with validation annotations)
    ├── repository/BookRepository.java  (Spring Data JPA repository)
    ├── service/BookService.java        (business logic)
    ├── controller/BookController.java  (REST endpoints)
    └── exception/
        ├── GlobalExceptionHandler.java (@ControllerAdvice)
        ├── ErrorResponse.java          (custom error body)
        └── BookNotFoundException.java
```

## How It Works
Request flow: `BookController` -> `BookService` -> `BookRepository` -> H2 database.
The controller maps each HTTP method to a service call, and the service uses the injected `BookRepository` (Spring Data JPA) to read and write the database.

## API Endpoints

| Method | URL               | Description        | Success status |
|--------|-------------------|--------------------|----------------|
| GET    | `/api/books`      | Get all books      | 200 OK         |
| GET    | `/api/books/{id}` | Get a book by id   | 200 OK         |
| POST   | `/api/books`      | Create a new book  | 201 Created    |
| PUT    | `/api/books/{id}` | Update a book      | 200 OK         |
| DELETE | `/api/books/{id}` | Delete a book      | 204 No Content |

Errors are returned as JSON, see **Validation and Error Handling** below.

### Book JSON
```json
{
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "isbn": "9780132350884",
  "price": 499.0
}
```

## Validation and Error Handling

`BookRequest` (used for POST and PUT) has these rules, checked because the controller parameter is marked `@Valid`:

| Field    | Rule                                  |
|----------|---------------------------------------|
| `title`  | required (not blank), max 100 chars   |
| `author` | required (not blank)                  |
| `price`  | must be greater than 0                |

`GlobalExceptionHandler` (`@ControllerAdvice`) turns exceptions into a standard `ErrorResponse`:

| Situation                              | Exception                              | Status |
|----------------------------------------|----------------------------------------|--------|
| Invalid request body                   | `MethodArgumentNotValidException`      | 400    |
| Malformed or missing JSON body         | `HttpMessageNotReadableException`      | 400    |
| Wrong id type, e.g. `/api/books/abc`   | `MethodArgumentTypeMismatchException`  | 400    |
| Book id does not exist                 | `BookNotFoundException`                | 404    |
| Any other unexpected error             | `Exception`                            | 500    |

### Example: invalid payload
Request: `POST /api/books`
```json
{ "title": "", "author": "", "price": -5 }
```
Response: `400 Bad Request`
```json
{
  "timestamp": "2026-12-10T12:00:00.123",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/books",
  "fieldErrors": {
    "title": "title is required",
    "author": "author is required",
    "price": "price must be greater than 0"
  }
}
```

### Example: book not found
`GET /api/books/9999` -> `404 Not Found`
```json
{
  "timestamp": "2026-12-10T12:00:00.123",
  "status": 404,
  "error": "Not Found",
  "message": "Book not found with id 9999",
  "path": "/api/books/9999"
}
```

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Start the application:
   ```bash
   # Windows
   mvnw.cmd spring-boot:run

   # Linux / macOS
   ./mvnw spring-boot:run
   ```
3. The API is available at `http://localhost:8080/api/books`.

H2 console (optional): http://localhost:8080/h2-console with JDBC URL `jdbc:h2:file:./data/bookdb`, user `sa`, empty password.
Stop the app before deleting the `data/` folder if you want a fresh database.

## Testing with Postman
Import `postman/book-crud.postman_collection.json` into Postman. It contains one request for each endpoint.
Run **Create book** first, then the others (they use id `1`). The `ERROR - ...` requests show the validation and error responses.

## Testing with curl (Linux / macOS / Git Bash)
```bash
# Create
curl -X POST http://localhost:8080/api/books -H "Content-Type: application/json" \
  -d '{"title":"Clean Code","author":"Robert C. Martin","isbn":"9780132350884","price":499.0}'

# Read all / read one
curl http://localhost:8080/api/books
curl http://localhost:8080/api/books/1

# Update
curl -X PUT http://localhost:8080/api/books/1 -H "Content-Type: application/json" \
  -d '{"title":"Clean Code 2nd Ed","author":"Robert C. Martin","isbn":"9780132350884","price":599.0}'

# Delete
curl -X DELETE http://localhost:8080/api/books/1
```

## Sample Responses
POST `/api/books` -> `201 Created`
```json
{"id":1,"title":"Clean Code","author":"Robert C. Martin","isbn":"9780132350884","price":499.0}
```
GET `/api/books/99` -> `404 Not Found`
```json
{"error":"Book not found with id 99"}
```

## Run Tests
```bash
mvnw.cmd test      # Windows
./mvnw test        # Linux / macOS
```

## Persistence Configuration
`src/main/resources/application.yml` configures the H2 datasource and JPA:
- `spring.datasource.url: jdbc:h2:file:./data/bookdb` stores data in a file, so it survives restarts.
- `spring.jpa.hibernate.ddl-auto: update` creates the `BOOK` table from the `@Entity` class.
- `spring.jpa.show-sql: true` prints the generated SQL in the console.

## Verify Persistence
1. Start the app and create a book with `POST /api/books`.
2. Check it with `GET /api/books`.
3. Stop the app (`Ctrl+C`) and start it again.
4. Call `GET /api/books` again. The book is still returned, which confirms the data is saved in the database.
5. Optionally open the H2 console and run `SELECT * FROM BOOK;`.

## Implementation Steps
1. Created `BookRequest`, a DTO with validation annotations (`@NotBlank`, `@Size`, `@Positive`).
2. Added `@Valid` to the `@RequestBody` parameters of the POST and PUT methods in `BookController`.
3. Defined `GlobalExceptionHandler` annotated with `@ControllerAdvice`.
4. Mapped `MethodArgumentNotValidException` (and other exceptions) to the custom `ErrorResponse`.
5. Tested invalid payload handling with Postman and automated MockMvc tests (`BookControllerValidationTest`).

## Troubleshooting
- **Port 8080 already in use:** add `server.port: 8081` to `application.yml`.
- **Java version error:** this project targets Java 17; any JDK 17 or newer works (`java -version`).
