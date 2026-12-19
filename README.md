# First Spring Boot REST API

A starter RESTful web service built with Java 17, Spring Boot, and Maven to learn controller mappings, query parameters, and API fundamentals.

## Tech Stack
- **Java:** 17
- **Spring Boot:** 4.2.1 (`spring-boot-starter-webmvc`)
- **Build Tool:** Maven

## API Endpoints

| Method | Endpoint | Query Param | Example Request | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/` | None | `http://localhost:8080/` | `Hello World` |
| `GET` | `/order` | `item` (required) | `http://localhost:8080/order?item=coffee` | `Your order for coffee has been recieved` |

## Project Structure
- `firstApp/src/main/java/com/codewith/firstApp/FirstAppApplication.java` — Main entry point
- `firstApp/src/main/java/com/codewith/firstApp/controllers/HelloController.java` — Handles the root (`/`) endpoint
- `firstApp/src/main/java/com/codewith/firstApp/controllers/OrderController.java` — Handles the `/order` endpoint with `@RequestParam`

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/Virtualbuddy06/my-first-api.git](https://github.com/Virtualbuddy06/my-first-api.git)
