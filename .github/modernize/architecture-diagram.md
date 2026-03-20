# Architecture Diagram

This diagram represents the current architecture of the RabbitMQ News Feed application, consisting of a news publisher client and a web application server with real-time broadcast capabilities.

## Application Architecture

```mermaid
flowchart TD
    subgraph Client["democlient - News Publisher JAR"]
        CLI["Console Input\nBufferedReader on stdin"]
        PUB["RabbitMQ Publisher\ncom.example.App\nJava 8 - AMQP Client 5.16.0"]
    end

    subgraph Broker["Message Broker"]
        MQ["RabbitMQ\nQueue: news\nHost: localhost:5672"]
    end

    subgraph Server["demo - Web Application WAR - Jetty 9.4"]
        CONS["RabbitMQ Consumer\nRabbitMQConsumer\nServletContextListener"]
        WS["WebSocket Server\nNewsWebSocket\njavax.websocket ServerEndpoint\n/news-websocket"]
        JSP["Web Frontend\nindex.jsp\njavax.servlet 3.1"]
    end

    subgraph Browser["Browser"]
        UI["User Interface\nHTML + JavaScript\nWebSocket Client"]
    end

    CLI -->|"user input"| PUB
    PUB -->|"basicPublish AMQP"| MQ
    MQ -->|"basicConsume AMQP"| CONS
    CONS -->|"broadcast message"| WS
    JSP -->|"HTTP GET"| Server
    WS -->|"WebSocket push"| UI
    UI -->|"WebSocket connect"| WS
```
