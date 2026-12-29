# FleetSync

REST backend for managing vehicles, drivers and trips. A learning project in layered Spring Boot design. **In progress.**

| Part | State |
| --- | --- |
| Vehicles: create, list, get, filter by type, update, delete | Working endpoints |
| Drivers: create, list, get, active only, update, deactivate | Service written, no endpoints yet |
| Trips and users | Data model only |
| Sign-in and roles | Planned |

**Design:** controller, service and repository layers; separate request and response objects; input validation; one place for error handling.

**Built with:** Java 17, Spring Boot, Spring Data JPA, MySQL, Lombok

## Run it

1. Create a MySQL database named `fleetsync_db`.
2. Set your own values in `src/main/resources/application.properties`.
3. `./mvnw spring-boot:run`, then try `GET http://localhost:8080/api/vehicles`
