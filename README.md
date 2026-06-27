# Spring Boot Advanced Interview Roadmap

## 1. Core Java Prerequisites
- JVM Internals
- Memory Management
- Garbage Collection
- Class Loading Process
- Reflection API
- Generics
- Collections Internals
- Concurrency
- CompletableFuture
- Executors
- Locks
- Streams API
- Functional Interfaces
- Optional
- Records
- Sealed Classes
- Virtual Threads (Java 21)
- Design Patterns

---

# 2. Spring Core

## IoC & Dependency Injection
- IoC Container
- BeanFactory vs ApplicationContext
- Dependency Injection Types
- Bean Scopes
- Lazy Initialization
- Circular Dependencies
- Dependency Resolution

## Bean Lifecycle
- Bean Creation
- Bean Initialization
- Bean Destruction
- BeanPostProcessor
- BeanFactoryPostProcessor
- InitializingBean
- DisposableBean
- @PostConstruct
- @PreDestroy

## Bean Configuration
- @Component
- @Service
- @Repository
- @Controller
- @Configuration
- @Bean
- @Import
- @ComponentScan
- Conditional Beans
- Profiles

## Spring Context
- ApplicationContext Hierarchy
- Environment
- Property Sources
- Resource Loading
- Events
- Event Listeners

---

# 3. Spring Boot Fundamentals

## Auto Configuration
- @EnableAutoConfiguration
- spring.factories / AutoConfiguration.imports
- Conditional Annotations
- Starter Dependencies

## Configuration
- application.properties
- application.yml
- @Value
- @ConfigurationProperties
- Relaxed Binding
- Profiles
- Environment Variables
- External Configuration

## Boot Startup
- SpringApplication
- Banner
- CommandLineRunner
- ApplicationRunner
- Lifecycle Events

---

# 4. Spring MVC

## DispatcherServlet
- Request Lifecycle
- Handler Mapping
- Handler Adapter
- View Resolver

## Controllers
- @RestController
- @Controller
- Request Mapping
- Path Variables
- Query Parameters
- Request Body
- Response Body

## Validation
- Bean Validation
- Custom Validators
- Validation Groups

## Exception Handling
- @ExceptionHandler
- @ControllerAdvice
- @RestControllerAdvice
- ResponseEntityExceptionHandler

## File Upload/Download

## Content Negotiation

## Message Converters

---

# 5. REST API Design

- REST Principles
- Richardson Maturity Model
- Idempotency
- Safe Methods
- Pagination
- Sorting
- Filtering
- Versioning
- HATEOAS
- Error Response Standards
- API Documentation
- OpenAPI
- Swagger

---

# 6. HTTP

- HTTP Methods
- Status Codes
- Headers
- Cookies
- Sessions
- Caching
- Compression
- Content Negotiation
- ETags
- CORS

---

# 7. Filters

- Servlet Filter Lifecycle
- Filter Chain
- OncePerRequestFilter
- Ordering
- Registration
- Request Wrapping
- Response Wrapping

---

# 8. Interceptors

- HandlerInterceptor
- preHandle
- postHandle
- afterCompletion
- Registration
- Ordering
- Path Patterns
- Execution Flow

---

# 9. Spring AOP

## Fundamentals
- Proxy-based AOP
- JDK Proxy
- CGLIB Proxy

## Advice Types
- Before
- After
- AfterReturning
- AfterThrowing
- Around

## Pointcuts
- execution()
- within()
- @annotation()
- args()
- bean()

## Join Points
## Aspect Ordering
## Self Invocation
## Limitations

---

# 10. Spring Security

## Authentication
- Authentication Flow
- AuthenticationManager
- AuthenticationProvider
- UserDetailsService

## Authorization
- Roles
- Authorities
- Method Security

## JWT
- JWT Structure
- Signing
- Validation
- Expiration
- Refresh Tokens

## Filters
- Security Filter Chain
- Custom Filters

## OAuth2 Basics

## CORS

## CSRF

---

# 11. Spring Data JPA

## JPA Fundamentals
- Entity Lifecycle
- Persistence Context
- Dirty Checking
- Entity States

## Entity Mapping
- Relationships
- Cascade Types
- Fetch Types
- Orphan Removal

## Repositories
- JpaRepository
- Custom Repository
- Query Methods

## Queries
- JPQL
- Native Queries
- Specifications
- Criteria API

## Transactions
- @Transactional
- Propagation
- Isolation
- Rollback Rules

## Locking
- Optimistic Locking
- Pessimistic Locking

## Performance
- N+1 Problem
- EntityGraph
- Batch Fetching
- Pagination

---

# 12. Database

- Connection Pooling
- HikariCP
- Indexing
- Transactions
- ACID
- Isolation Levels
- Deadlocks
- Migration
- Flyway
- Liquibase

---

# 13. Caching

- Spring Cache
- Cache Abstraction
- Redis
- Cache Eviction
- TTL
- Cache Aside
- Write Through
- Write Behind

---

# 14. Scheduling & Async

## Scheduling
- @Scheduled
- Cron
- Fixed Rate
- Fixed Delay

## Async
- @Async
- ThreadPoolTaskExecutor
- CompletableFuture
- Exception Handling

---

# 15. Messaging

- RabbitMQ
- Kafka
- JMS
- Producer
- Consumer
- Dead Letter Queue
- Retry
- Idempotent Consumers
- Event Driven Architecture

---

# 16. HTTP Clients

## RestTemplate
- Configuration
- Interceptors
- Error Handling

## RestClient
- Fluent API
- Configuration

## OpenFeign
- Configuration
- Encoders
- Decoders
- Interceptors
- Retry
- Error Decoder
- Fallback

## WebClient
- Reactive Calls
- Filters
- ExchangeFilterFunction

---

# 17. Microservices

- API Gateway
- Service Discovery
- Config Server
- Circuit Breaker
- Bulkhead
- Retry
- Rate Limiting
- Distributed Tracing
- Centralized Logging
- JWT Propagation
- Service-to-Service Authentication

---

# 18. Spring Cloud

- Eureka
- Config Server
- OpenFeign
- Gateway
- Resilience4j
- Load Balancer

---

# 19. Resilience

- Retry
- Timeout
- Circuit Breaker
- Bulkhead
- Rate Limiter
- Fallback

---

# 20. Actuator

- Health Checks
- Metrics
- Info
- Prometheus
- Micrometer
- Custom Endpoints

---

# 21. Logging

- SLF4J
- Logback
- MDC
- Structured Logging
- Correlation IDs
- Request IDs
- Log Levels

---

# 22. Testing

## Unit Testing
- JUnit 5
- Mockito
- AssertJ

## Spring Testing
- @SpringBootTest
- @WebMvcTest
- @DataJpaTest
- @MockBean

## Integration Testing
- Testcontainers
- MockMvc
- WebTestClient

---

# 23. Validation

- Bean Validation
- Custom Constraints
- Validation Groups
- Nested Validation

---

# 24. Serialization

- Jackson
- ObjectMapper
- Custom Serializers
- Custom Deserializers
- Views
- Mixins

---

# 25. File Handling

- Multipart Upload
- Streaming Downloads
- Large File Processing

---

# 26. Docker

- Dockerfile
- Multi-stage Builds
- Docker Compose
- Spring Profiles

---

# 27. Kubernetes

- Pods
- Deployments
- Services
- ConfigMaps
- Secrets
- Ingress
- Liveness Probe
- Readiness Probe

---

# 28. Observability

- Micrometer
- Prometheus
- Grafana
- OpenTelemetry
- Zipkin
- Jaeger

---

# 29. Performance Tuning

- JVM Tuning
- Thread Pools
- Connection Pools
- Heap Dumps
- Profiling
- Memory Leaks
- GC Analysis

---

# 30. Common Interview Topics

- Bean Lifecycle
- Auto Configuration Internals
- DispatcherServlet Flow
- Spring Security Filter Chain
- Transaction Internals
- Proxy vs CGLIB
- @Transactional Pitfalls
- AOP Internals
- Circular Dependencies
- Singleton Thread Safety
- REST Best Practices
- JPA Performance
- Hibernate Caching
- JWT Flow
- Exception Handling Strategy
- API Versioning
- Idempotency
- Optimistic vs Pessimistic Locking
- Feign vs RestClient vs WebClient
- Filters vs Interceptors vs AOP vs Controller Advice
- Microservice Communication Patterns
- Distributed Transactions
- Saga Pattern
- Outbox Pattern
- Event-Driven Architecture
- CAP Theorem
- CQRS Basics

---

# 31. Bonus Topics

- Reactive Programming
- Spring WebFlux
- Reactor
- R2DBC
- GraphQL
- gRPC
- Spring Modulith
- Native Images (GraalVM)
- Virtual Threads
- Spring AI Basics