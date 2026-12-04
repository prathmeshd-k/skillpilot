# Book CRUD REST API

A Spring Boot REST API that provides full CRUD (Create, Read, Update, Delete) operations for a `Book` entity, backed by Spring Data JPA and an in-memory H2 database.

## Tech Stack
- Java 17
- Spring Boot 3.5.0 (Spring Web, Spring Data JPA, Validation)
- H2 in-memory database
- Maven (Maven Wrapper included)

## Project Structure
```
book-crud/
├── pom.xml
├── mvnw / mvnw.cmd
├── postman/book-crud.postman_collection.json
└── src/main/java/com/skillpilot/bookcrud/
    ├── BookCrudApplication.java        (entry point)
    ├── model/Book.java                 (JPA entity)
    ├── repository/BookRepository.java  (Spring Data JPA repository)
    ├── service/BookService.java        (business logic)
    ├── controller/BookController.java  (REST endpoints)
    └── exception/                      (404 and validation error handling)
```

## How It Works
Request flow: `BookController` -> `BookService` -> `BookRepository` -> H2 database.
The controller maps each HTTP method to a service call, and the service uses the repository for persistence.

## API Endpoints

| Method | URL               | Description        | Success status |
|--------|-------------------|--------------------|----------------|
| GET    | `/api/books`      | Get all books      | 200 OK         |
| GET    | `/api/books/{id}` | Get a book by id   | 200 OK         |
| POST   | `/api/books`      | Create a new book  | 201 Created    |
| PUT    | `/api/books/{id}` | Update a book      | 200 OK         |
| DELETE | `/api/books/{id}` | Delete a book      | 204 No Content |

Errors: `404 Not Found` if the id does not exist, `400 Bad Request` if validation fails
(title and author are required, price must be greater than 0).

### Book JSON
```json
{
  "title": "Clean Code",
  "author": "Robert C. Martin",
  "isbn": "9780132350884",
  "price": 499.0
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

H2 console (optional): http://localhost:8080/h2-console with JDBC URL `jdbc:h2:mem:bookdb`, user `sa`, empty password.

## Testing with Postman
Import `postman/book-crud.postman_collection.json` into Postman. It contains one request for each endpoint.
Run **Create book** first, then the others (they use id `1`).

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

## Implementation Steps
1. Defined the `Book` entity class with JPA annotations and validation.
2. Created the `BookRepository` interface extending `JpaRepository`.
3. Implemented `BookController` with GET, POST, PUT and DELETE methods.
4. Mapped each HTTP method to a `BookService` call.
5. Tested every endpoint with Postman.

## Troubleshooting
- **Port 8080 already in use:** add `server.port=8081` to `application.properties`.
- **Java version error:** this project targets Java 17; any JDK 17 or newer works (`java -version`).
