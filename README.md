# Communication Protocols Playground

A hands-on lab for learning and comparing communication protocols across the full stack. Each subfolder contains a minimal runnable example (server + client) for a specific protocol.

> **Goal:** understand the trade-offs between protocols — not just what they are, but *when* and *why* to reach for each one.

---

## Categories

| # | Category | Protocols |
|---|----------|-----------|
| 01 | [Request / Response](01-request-response/) | HTTP/REST, HTTP/2, HTTP/3, gRPC, gRPC-Web, tRPC, GraphQL, SOAP, JSON-RPC, XML-RPC, Apache Thrift, Cap'n Proto, RSocket |
| 02 | [Realtime & Streaming](02-realtime-streaming/) | WebSocket, Socket.IO, SSE, Polling, WebRTC Data Channels, SignalR, GraphQL Subscriptions, WebTransport, Matrix |
| 03 | [Messaging & Brokers](03-messaging-brokers/) | AMQP/RabbitMQ, MQTT, STOMP, Kafka, NATS, Redis Pub/Sub, Redis Streams, Apache Pulsar, ZeroMQ, AWS SQS/SNS, GCP Pub/Sub |
| 04 | [Low-Level Sockets](04-low-level-sockets/) | TCP, UDP, Unix Domain Sockets, Named Pipes, SSH, FTP/SFTP |
| 05 | [IoT & Industrial](05-iot-industrial/) | CoAP, OPC-UA, DDS, XMPP, Matter, Thread, LoRaWAN, Bluetooth/BLE |
| 06 | [Event-Driven](06-event-driven/) | Webhooks, CloudEvents, CDC/Debezium |
| 07 | [Peer-to-Peer](07-p2p/) | libp2p, BitTorrent |
| 08 | [AI Agent Protocols](08-ai-agent-protocols/) | MCP, A2A, AP2, AG-UI |

---

## Comparison Table

| Protocol | Category | Transport | Sync/Async | Broker | Payload | Typical Use Case |
|----------|----------|-----------|------------|--------|---------|-----------------|
| HTTP/REST | Request/Response | TCP | Sync | No | JSON/XML | Web APIs |
| HTTP/2 | Request/Response | TCP | Sync/Async | No | Binary frames | Multiplexed web APIs |
| HTTP/3 + QUIC | Request/Response | UDP | Sync/Async | No | Binary frames | Low-latency web APIs |
| gRPC | Request/Response | HTTP/2 | Sync/Async | No | Protobuf | Microservices RPC |
| gRPC-Web | Request/Response | HTTP/1.1+HTTP/2 | Sync/Async | No | Protobuf | Browser → gRPC backend |
| tRPC | Request/Response | HTTP | Sync/Async | No | JSON | Full-stack TypeScript |
| GraphQL | Request/Response | HTTP | Sync | No | JSON | Flexible client-driven APIs |
| SOAP | Request/Response | HTTP/SMTP | Sync | No | XML | Enterprise/legacy web services |
| JSON-RPC | Request/Response | HTTP/TCP | Sync/Async | No | JSON | Simple RPC |
| XML-RPC | Request/Response | HTTP | Sync | No | XML | Legacy RPC |
| Apache Thrift | Request/Response | TCP | Sync/Async | No | Binary/JSON | Cross-language RPC |
| Cap'n Proto | Request/Response | TCP | Async | No | Binary | High-performance RPC |
| RSocket | Request/Response | TCP/WebSocket | Async | No | Binary | Reactive microservices |
| WebSocket | Realtime/Streaming | TCP | Async | No | Binary/Text | Bidirectional real-time |
| Socket.IO | Realtime/Streaming | TCP | Async | No | JSON | Real-time web apps |
| SSE | Realtime/Streaming | HTTP | Async | No | Text | Server push / live feeds |
| Polling | Realtime/Streaming | HTTP | Sync | No | JSON | Simple periodic updates |
| WebRTC Data Channels | Realtime/Streaming | UDP | Async | No | Binary | P2P browser data |
| SignalR | Realtime/Streaming | WebSocket/HTTP | Async | No | JSON | .NET real-time apps |
| GraphQL Subscriptions | Realtime/Streaming | WebSocket | Async | No | JSON | Live GraphQL data |
| WebTransport | Realtime/Streaming | HTTP/3 | Async | No | Binary | Low-latency browser streams |
| Matrix | Realtime/Streaming | HTTP/WebSocket | Async | Yes | JSON | Federated real-time messaging |
| AMQP / RabbitMQ | Messaging/Brokers | TCP | Async | Yes | Binary/JSON | Task queues, microservices |
| MQTT | Messaging/Brokers | TCP | Async | Yes | Binary | IoT telemetry |
| STOMP | Messaging/Brokers | TCP/WebSocket | Async | Yes | Text | Simple message queues |
| Apache Kafka | Messaging/Brokers | TCP | Async | Yes | Binary | Event streaming, log |
| NATS | Messaging/Brokers | TCP | Async | Yes | Binary | Cloud-native messaging |
| Redis Pub/Sub | Messaging/Brokers | TCP | Async | Yes | Text | Lightweight broadcast |
| Redis Streams | Messaging/Brokers | TCP | Async | Yes | Binary | Persistent event log |
| Apache Pulsar | Messaging/Brokers | TCP | Async | Yes | Binary | Multi-tenant event streaming |
| ZeroMQ | Messaging/Brokers | TCP/IPC | Async | No | Binary | Brokerless messaging |
| AWS SQS / SNS | Messaging/Brokers | HTTPS | Async | Yes | JSON | Cloud-managed queues |
| GCP Pub/Sub | Messaging/Brokers | HTTPS | Async | Yes | Binary/JSON | Cloud-managed event bus |
| TCP | Low-Level Sockets | TCP | Sync/Async | No | Binary | Reliable byte-stream transport |
| UDP | Low-Level Sockets | UDP | Async | No | Binary | Low-latency/unreliable transport |
| Unix Domain Sockets | Low-Level Sockets | IPC | Sync/Async | No | Binary | Local IPC (same host) |
| Named Pipes | Low-Level Sockets | IPC | Sync/Async | No | Binary | Local IPC (same host) |
| SSH | Low-Level Sockets | TCP | Sync/Async | No | Binary | Secure remote shell & tunneling |
| FTP / SFTP | Low-Level Sockets | TCP | Sync | No | Binary | File transfer |
| CoAP | IoT/Industrial | UDP | Sync/Async | No | Binary | Constrained IoT devices |
| OPC-UA | IoT/Industrial | TCP | Sync/Async | No | Binary | Industrial automation |
| DDS | IoT/Industrial | UDP/TCP | Async | No | Binary | Real-time distributed systems |
| XMPP | IoT/Industrial | TCP | Async | Yes | XML | Presence / IoT messaging |
| Matter | IoT/Industrial | TCP/UDP | Async | No | Binary | Unified smart home standard |
| Thread | IoT/Industrial | UDP (IEEE 802.15.4) | Async | No | Binary | Low-power IoT mesh networking |
| LoRaWAN | IoT/Industrial | LoRa | Async | Yes | Binary | Long-range low-power IoT |
| Bluetooth / BLE | IoT/Industrial | Bluetooth | Async | No | Binary | Short-range device communication |
| Webhooks | Event-Driven | HTTP | Async | No | JSON | Event notifications |
| CloudEvents | Event-Driven | HTTP/AMQP/Kafka | Async | Optional | JSON/Binary | Interoperable event schema |
| CDC / Debezium | Event-Driven | Kafka/AMQP | Async | Yes | JSON/Avro | Database change capture |
| libp2p | P2P | TCP/UDP | Async | No | Binary | Decentralised networking |
| BitTorrent | P2P | TCP/UDP | Async | No | Binary | P2P file distribution |
| MCP | AI Agent | HTTP/stdio | Async | No | JSON | LLM ↔ tool/context integration |
| A2A | AI Agent | HTTP | Async | No | JSON | Agent-to-agent task delegation |
| AP2 | AI Agent | HTTP | Async | No | JSON | Agent payment & monetisation |
| AG-UI | AI Agent | HTTP/WebSocket | Async | No | JSON | Agent ↔ UI streaming events |

---

## Progress

### 01 — Request / Response
- [ ] HTTP/REST — [01-request-response/01-http-rest](01-request-response/01-http-rest/)
- [ ] HTTP/2 — [01-request-response/02-http2](01-request-response/02-http2/)
- [ ] HTTP/3 + QUIC — [01-request-response/03-http3-quic](01-request-response/03-http3-quic/)
- [ ] gRPC — [01-request-response/04-grpc](01-request-response/04-grpc/)
- [ ] gRPC-Web — [01-request-response/05-grpc-web](01-request-response/05-grpc-web/)
- [ ] tRPC — [01-request-response/06-trpc](01-request-response/06-trpc/)
- [ ] GraphQL — [01-request-response/07-graphql](01-request-response/07-graphql/)
- [ ] SOAP — [01-request-response/08-soap](01-request-response/08-soap/)
- [ ] JSON-RPC — [01-request-response/09-json-rpc](01-request-response/09-json-rpc/)
- [ ] XML-RPC — [01-request-response/10-xml-rpc](01-request-response/10-xml-rpc/)
- [ ] Apache Thrift — [01-request-response/11-apache-thrift](01-request-response/11-apache-thrift/)
- [ ] Cap'n Proto — [01-request-response/12-capn-proto](01-request-response/12-capn-proto/)
- [ ] RSocket — [01-request-response/13-rsocket](01-request-response/13-rsocket/)

### 02 — Realtime & Streaming
- [ ] WebSocket — [02-realtime-streaming/01-websocket](02-realtime-streaming/01-websocket/)
- [ ] Socket.IO — [02-realtime-streaming/02-socket-io](02-realtime-streaming/02-socket-io/)
- [ ] Server-Sent Events — [02-realtime-streaming/03-server-sent-events](02-realtime-streaming/03-server-sent-events/)
- [ ] Polling — [02-realtime-streaming/04-polling](02-realtime-streaming/04-polling/)
- [ ] WebRTC Data Channels — [02-realtime-streaming/05-webrtc-data-channels](02-realtime-streaming/05-webrtc-data-channels/)
- [ ] SignalR — [02-realtime-streaming/06-signalr](02-realtime-streaming/06-signalr/)
- [ ] GraphQL Subscriptions — [02-realtime-streaming/07-graphql-subscriptions](02-realtime-streaming/07-graphql-subscriptions/)
- [ ] WebTransport — [02-realtime-streaming/08-webtransport](02-realtime-streaming/08-webtransport/)
- [ ] Matrix — [02-realtime-streaming/09-matrix](02-realtime-streaming/09-matrix/)

### 03 — Messaging & Brokers
- [ ] AMQP / RabbitMQ — [03-messaging-brokers/01-amqp-rabbitmq](03-messaging-brokers/01-amqp-rabbitmq/)
- [ ] MQTT — [03-messaging-brokers/02-mqtt](03-messaging-brokers/02-mqtt/)
- [ ] STOMP — [03-messaging-brokers/03-stomp](03-messaging-brokers/03-stomp/)
- [ ] Apache Kafka — [03-messaging-brokers/04-kafka](03-messaging-brokers/04-kafka/)
- [ ] NATS — [03-messaging-brokers/05-nats](03-messaging-brokers/05-nats/)
- [ ] Redis Pub/Sub — [03-messaging-brokers/06-redis-pubsub](03-messaging-brokers/06-redis-pubsub/)
- [ ] Redis Streams — [03-messaging-brokers/07-redis-streams](03-messaging-brokers/07-redis-streams/)
- [ ] Apache Pulsar — [03-messaging-brokers/08-apache-pulsar](03-messaging-brokers/08-apache-pulsar/)
- [ ] ZeroMQ — [03-messaging-brokers/09-zeromq](03-messaging-brokers/09-zeromq/)
- [ ] AWS SQS / SNS — [03-messaging-brokers/10-aws-sqs-sns](03-messaging-brokers/10-aws-sqs-sns/)
- [ ] GCP Pub/Sub — [03-messaging-brokers/11-gcp-pubsub](03-messaging-brokers/11-gcp-pubsub/)

### 04 — Low-Level Sockets
- [ ] TCP — [04-low-level-sockets/01-tcp](04-low-level-sockets/01-tcp/)
- [ ] UDP — [04-low-level-sockets/02-udp](04-low-level-sockets/02-udp/)
- [ ] Unix Domain Sockets — [04-low-level-sockets/03-unix-domain-sockets](04-low-level-sockets/03-unix-domain-sockets/)
- [ ] Named Pipes — [04-low-level-sockets/04-named-pipes](04-low-level-sockets/04-named-pipes/)
- [ ] SSH — [04-low-level-sockets/05-ssh](04-low-level-sockets/05-ssh/)
- [ ] FTP / SFTP — [04-low-level-sockets/06-ftp-sftp](04-low-level-sockets/06-ftp-sftp/)

### 05 — IoT & Industrial
- [ ] CoAP — [05-iot-industrial/01-coap](05-iot-industrial/01-coap/)
- [ ] OPC-UA — [05-iot-industrial/02-opc-ua](05-iot-industrial/02-opc-ua/)
- [ ] DDS — [05-iot-industrial/03-dds](05-iot-industrial/03-dds/)
- [ ] XMPP — [05-iot-industrial/04-xmpp](05-iot-industrial/04-xmpp/)
- [ ] Matter — [05-iot-industrial/05-matter](05-iot-industrial/05-matter/)
- [ ] Thread — [05-iot-industrial/06-thread](05-iot-industrial/06-thread/)
- [ ] LoRaWAN — [05-iot-industrial/07-lorawan](05-iot-industrial/07-lorawan/)
- [ ] Bluetooth / BLE — [05-iot-industrial/08-bluetooth-ble](05-iot-industrial/08-bluetooth-ble/)

### 06 — Event-Driven
- [ ] Webhooks — [06-event-driven/01-webhooks](06-event-driven/01-webhooks/)
- [ ] CloudEvents — [06-event-driven/02-cloudevents](06-event-driven/02-cloudevents/)
- [ ] CDC / Debezium — [06-event-driven/03-cdc-debezium](06-event-driven/03-cdc-debezium/)

### 07 — Peer-to-Peer
- [ ] libp2p — [07-p2p/01-libp2p](07-p2p/01-libp2p/)
- [ ] BitTorrent — [07-p2p/02-bittorrent](07-p2p/02-bittorrent/)

### 08 — AI Agent Protocols
- [ ] MCP — [08-ai-agent-protocols/01-mcp](08-ai-agent-protocols/01-mcp/)
- [ ] A2A — [08-ai-agent-protocols/02-a2a](08-ai-agent-protocols/02-a2a/)
- [ ] AP2 — [08-ai-agent-protocols/03-ap2](08-ai-agent-protocols/03-ap2/)
- [ ] AG-UI — [08-ai-agent-protocols/04-ag-ui](08-ai-agent-protocols/04-ag-ui/)
