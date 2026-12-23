# Wikimedia stream

Two Spring Boot apps that move live Wikimedia edits through Kafka. The producer reads the public stream of recent changes, and the consumer parses each event and logs its details.

**Stack:** Java 17 · Spring Boot 3.3 · Spring WebFlux (WebClient) · Apache Kafka

```mermaid
flowchart LR
    wiki([Wikimedia recentchange stream]) --> producer["w-producer<br/>WebClient"]
    producer -->|wikimedia-stream| kafka{{Kafka}}
    kafka --> consumer["w-consumer<br/>parses and logs events"]
```

## Quick start

You need JDK 17, Maven and a Kafka broker on `localhost:9092`.

1. Start the producer, then the consumer in another terminal:

    ```bash
    cd w-producer && mvn spring-boot:run
    cd w-consumer && mvn spring-boot:run
    ```

2. Start reading the stream:

    ```bash
    curl http://localhost:8081/api/v1/wikimedia
    ```

The consumer's log then shows the type, title, user and comment of each change, with extra details for edits and categorizations.
