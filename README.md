# Task Manager

A simple RESTful API for managing tasks built with Spring Boot. This application allows users to create and retrieve tasks with basic CRUD operations.

## Features

- Create new tasks with title and description
- Retrieve all tasks
- Task status management (TODO, DOING, DONE)
- Automatic timestamping for task creation
- In-memory H2 database for development
- Docker containerization
- Kubernetes deployment support

## Tech Stack

- **Java**: 17
- **Spring Boot**: 3.5.9
- **Spring Data JPA**: For data persistence
- **H2 Database**: In-memory database for development
- **Maven**: Build tool
- **Lombok**: For reducing boilerplate code
- **Docker**: Containerization
- **Kubernetes**: Orchestration

## Prerequisites

Before running this application, make sure you have the following installed:

- Java 17 or higher
- Maven 3.6+ (or use the included Maven Wrapper)
- Docker (for containerized deployment)
- Kubernetes cluster (for K8s deployment, optional)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd taskManager
   ```

2. Build the project using Maven:
   ```bash
   ./mvnw clean install
   ```

## Running the Application

### Local Development

1. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```

2. The application will start on `http://localhost:8080`

3. Access the H2 console at `http://localhost:8080/h2-console` (credentials: sa, empty password)

### Using Docker

1. Build the Docker image:
   ```bash
   docker build -f Dockerfile.build -t taskmanager:latest .
   ```

2. Run the container:
   ```bash
   docker run -p 8080:8080 taskmanager:latest
   ```

### Kubernetes Deployment

1. Ensure you have a Kubernetes cluster running (e.g., Minikube)

2. Apply the Kubernetes manifests:
   ```bash
   kubectl apply -f k8s/
   ```

3. The service will be exposed on NodePort 30007

## API Documentation

The API provides the following endpoints:

### Create a Task
- **Endpoint**: `POST /api/tasks`
- **Request Body**:
  ```json
  {
    "title": "Task Title",
    "description": "Task Description"
  }
  ```
- **Response**: [`TaskResponseDto`](src/main/java/com/example/taskManager/dto/TaskResponseDto.java)
  ```json
  {
    "id": 1,
    "title": "Task Title",
    "description": "Task Description",
    "status": "TODO",
    "createdAt": "2023-01-01T12:00:00"
  }
  ```

### Get All Tasks
- **Endpoint**: `GET /api/tasks`
- **Response**: Array of [`TaskResponseDto`](src/main/java/com/example/taskManager/dto/TaskResponseDto.java)
  ```json
  [
    {
      "id": 1,
      "title": "Task Title",
      "description": "Task Description",
      "status": "TODO",
      "createdAt": "2023-01-01T12:00:00"
    }
  ]
  ```

## Database

The application uses H2 in-memory database for development. Configuration can be found in [`application.properties`](src/main/resources/application.properties).

- URL: `jdbc:h2:mem:testdb`
- Username: `sa`
- Password: (empty)

## Project Structure

```
src/
├── main/
│   ├── java/com/example/taskManager/
│   │   ├── TaskManagerApplication.java          # Main application class
│   │   ├── controller/
│   │   │   └── TaskController.java              # REST API endpoints
│   │   ├── dto/
│   │   │   ├── TaskRequestDto.java              # Request DTO
│   │   │   └── TaskResponseDto.java             # Response DTO
│   │   ├── entity/
│   │   │   ├── Task.java                        # Task entity
│   │   │   └── TaskStatus.java                  # Task status enum
│   │   ├── repository/
│   │   │   └── TaskRepository.java              # Data access layer
│   │   └── service/
│   │       └── TaskService.java                 # Business logic layer
│   └── resources/
│       └── application.properties               # Application configuration
└── test/
    └── java/com/example/taskManager/
        └── TaskManagerApplicationTests.java     # Unit tests
```

## Configuration

Environment-specific configurations can be set in the `.env` file or through system properties.

## Testing

Run the tests using Maven:
```bash
./mvnw test
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Spring Boot for the framework
- H2 Database for in-memory storage
- Docker for containerization
- Kubernetes for orchestration# taskmanager-spring-gitops
