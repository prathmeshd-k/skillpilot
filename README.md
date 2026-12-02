# Spring Boot Hello REST API

A simple Spring Boot application that exposes a REST endpoint `/hello` returning a JSON "Hello, World!" response.

## Tech Stack
- Java 17
- Spring Boot 3.5.0 (spring-boot-starter-web)
- Maven (Maven Wrapper included)

## Project Structure
```
demo/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/java/com/skillpilot/demo/
    │   ├── DemoApplication.java      (application entry point)
    │   └── HelloController.java      (@RestController with /hello)
    ├── main/resources/application.properties
    └── test/java/com/skillpilot/demo/DemoApplicationTests.java
```

## Endpoint

| Method | URL      | Description                          |
|--------|----------|--------------------------------------|
| GET    | `/hello` | Returns a Hello, World! JSON message |

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/prathmeshd-k/skillp2.git
   cd skillp2
   ```
2. Start the application:
   ```bash
   # Windows
   mvnw.cmd spring-boot:run

   # Linux / macOS
   ./mvnw spring-boot:run
   ```
   (or `mvn spring-boot:run` if Maven is installed)
3. Open http://localhost:8080/hello in your browser, or run:
   ```bash
   curl http://localhost:8080/hello
   ```

## Sample Response
```json
{"message":"Hello, World!"}
```

## Run Tests
```bash
mvnw.cmd test      # Windows
./mvnw test        # Linux / macOS
```

## Implementation Steps
1. Created a Spring Boot starter project using Spring Initializr (Maven, Java, Spring Web).
2. Added a `@RestController` class named `HelloController`.
3. Defined a `@GetMapping("/hello")` method that returns a `Map` (serialized to JSON automatically).
4. Ran the application and tested the endpoint in the browser.
5. Verified the JSON response: `{"message":"Hello, World!"}`.

## Troubleshooting
- **Port 8080 already in use:** add `server.port=8081` to `src/main/resources/application.properties`.
- **Java version error:** this project targets Java 17. Check with `java -version`, or lower `<java.version>` in `pom.xml` to match your JDK.
