# JobApp

A Spring Boot web application for job management.

## Tech Stack

- **Java 21**
- **Spring Boot 3.5.8**
- **Maven** for dependency management
- **Lombok** for reducing boilerplate code
- **JSP & JSTL** for view templates
- **Apache Tomcat** embedded server

## Getting Started

### Prerequisites

- Java 21 or higher
- Maven 3.6+ (or use the included Maven wrapper)

### Running the Application

1. Clone the repository
2. Navigate to the project directory
3. Run the application:

```bash
./mvnw spring-boot:run
```

Or on Windows:
```cmd
mvnw.cmd spring-boot:run
```

The application will start on `http://localhost:8080`

### Building the Project

```bash
./mvnw clean package
```

## Project Structure

```
src/
├── main/
│   ├── java/           # Java source code
│   ├── resources/      # Application resources
│   └── webapp/         # Web assets (JSP views, CSS)
└── test/               # Test files
```

## Development

This is a demo Spring Boot project showcasing web application development with JSP views and basic job management functionality.