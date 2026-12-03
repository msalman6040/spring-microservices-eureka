# Spring Boot Microservices with Eureka Service Discovery

Three Spring Boot services that demonstrate **service discovery** with **Spring Cloud Netflix Eureka**: two services register with a discovery server, and one calls the other **by service name** instead of a hard-coded host and port.

> Built during the Full Stack Java Developer bootcamp at RajaShekhar Trainings.

## Architecture
```
                 ┌──────────────────────────┐
                 │ discovery-eureka-server  │  :8761
                 └──────────▲───────▲───────┘
                  registers │       │ registers
        ┌───────────────────┴┐     ┌┴───────────────────┐
        │   school-service   │────▶│  student-service   │
        │       :2222        │ GET │       :1111        │
        └────────────────────┘     └────────────────────┘
         calls http://student-service/... via @LoadBalanced RestTemplate
```

| Service | Port | Role |
|---|---|---|
| `discovery-eureka-server` | 8761 | Eureka registry (`@EnableEurekaServer`) |
| `student-service` | 1111 | Returns the students for a school |
| `school-service` | 2222 | Returns school details, fetching students from `student-service` |

## Tech stack
Java, Spring Boot 2.7, Spring Cloud 2021.0.3 (Netflix Eureka, Spring Cloud LoadBalancer), Maven

## Running locally
Start each service in its own terminal, **discovery server first**:
```bash
cd discovery-eureka-server && ./mvnw spring-boot:run
cd student-service && ./mvnw spring-boot:run
cd school-service && ./mvnw spring-boot:run
```
- Eureka dashboard: http://localhost:8761 (both services should be listed)
- Try it: http://localhost:2222/getSchoolDetails/abcschool

## What I learned
- How client services register with a Eureka server
- Calling another service by name with a `@LoadBalanced` `RestTemplate`
- Running and debugging several Spring Boot services together
