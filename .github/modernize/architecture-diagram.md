# Architecture Diagram

A Java-based real-time news feed application composed of a publisher client and a WAR web application that bridges RabbitMQ messaging to browser clients via WebSocket.

## Application Architecture

```mermaid
flowchart TD
    subgraph Publisher["democlient — Maven JAR (Java 8)"]
        APP["App.java\nRabbitMQ News Publisher\nGson 2.8.9 · amqp-client 5.16.0"]
    end

    subgraph MQ["Message Broker"]
        RABBIT["RabbitMQ\nAMQP 0-9-1\nQueue: news\nlocalhost:5672"]
    end

    subgraph WebApp["demo — Maven WAR (Java 8 · Servlet 3.1 · Jetty 9.4)"]
        CONSUMER["RabbitMQConsumer.java\nServletContextListener\namqp-client 5.16.0"]
        WS["NewsWebSocket.java\nServerEndpoint /news-websocket\njavax.websocket 1.1"]
    end

    subgraph Clients["Browser Clients"]
        BROWSER["Web Browser\nWebSocket Client\nlocalhost:8080/demo"]
    end

    APP -- "basicPublish AMQP" --> RABBIT
    RABBIT -- "basicConsume AMQP" --> CONSUMER
    CONSUMER -- "broadcast" --> WS
    WS -- "WebSocket text frames" --> BROWSER
```
