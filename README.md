# Premier League Stats API

A REST API built with **Java 21** and **Spring Boot** to browse and manage Premier League player statistics (goals, assists, minutes played, xG, and more), backed by a **PostgreSQL** database.

## Tech stack

- Java 21
- Spring Boot 3.5 (Spring Web, Spring Data JPA / Hibernate)
- PostgreSQL
- Maven

## Features

- Full CRUD on players (create, read, update, delete)
- JSON responses with proper HTTP status codes (`201 Created`, `404 Not Found`, etc.)
- Filtering by team, player name, position or nation
- Combined filter by team and position
- Layered architecture: controller, service, repository

## API endpoints

Base URL: `http://localhost:8080/api/v1/player`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/player` | Get all players |
| GET | `/api/v1/player?team={team}` | Get players from a team |
| GET | `/api/v1/player?name={name}` | Search players by name |
| GET | `/api/v1/player?position={position}` | Get players by position |
| GET | `/api/v1/player?nation={nation}` | Get players by nation |
| GET | `/api/v1/player?team={team}&position={position}` | Get players from a team at a given position |
| POST | `/api/v1/player` | Add a new player |
| PUT | `/api/v1/player` | Update an existing player (matched by name) |
| DELETE | `/api/v1/player/{playerName}` | Delete a player |

### Example requests

```bash
# All forwards from Liverpool
curl "http://localhost:8080/api/v1/player?team=Liverpool&position=FW"

# Search by name
curl "http://localhost:8080/api/v1/player?name=salah"

# Delete a player
curl -X DELETE "http://localhost:8080/api/v1/player/Mohamed%20Salah"
```

## Getting started

### Prerequisites

- Java 21
- PostgreSQL running locally on port 5432, with a database named `springdb`
- A `player_statistic` table with the player data

### Run the project

```bash
# Set the database password
export DB_PASSWORD=your_password

# Start the API
./mvnw spring-boot:run
```

The API will be available at `http://localhost:8080`.

## Project structure

```
src/main/java/com/pl/premier_zone/
├── PremierZoneApplication.java   # Entry point
└── player/
    ├── Player.java               # JPA entity (player_statistic table)
    ├── PlayerController.java     # REST endpoints
    ├── PlayerService.java        # Business logic and filtering
    └── PlayerRepository.java     # Data access (Spring Data JPA)
```

## Possible improvements

- Move filtering to the database with Spring Data JPA query methods instead of filtering in memory
- Add pagination for large result sets
- Add unit and integration tests for the service and controller
