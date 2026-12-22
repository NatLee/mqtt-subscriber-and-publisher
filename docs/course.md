[Back to the README](../README.md)

# About the course

## Quick start

You need Docker with Compose v2. Nothing else: Python runs in a container.

```bash
git clone https://github.com/NatLee/mqtt-subscriber-and-publisher.git
cd mqtt-subscriber-and-publisher
docker compose run --rm course
```

The first run builds a small Python image and starts the broker. Then it lists
the lessons:

```text
MQTT hands-on course. Pick a lesson:

   1  Connect and log in
   2  Topics and wildcards
   3  QoS 0, 1 and 2
   4  Retained messages
   5  Last will and testament
   6  Clean and persistent sessions
   7  MQTT 5: user properties
   8  MQTT 5: message expiry
   9  MQTT 5: shared subscriptions
  10  MQTT 5: request / response

usage: python -m lessons [NUMBER | all]
(in Docker: docker compose run --rm course NUMBER)
```

Run one with `docker compose run --rm course 3`, all of them with
`docker compose run --rm course all`, and stop the broker with
`docker compose down`.

## Lessons

| # | Lesson | You'll see |
|---|---|---|
| 1 | [Connect and log in](../lessons/01_connect.md) | Mosquitto 2 refusing anonymous clients, CONNACK reason codes, `$SYS` topics |
| 2 | [Topics and wildcards](../lessons/02_topics.md) | which of five filters (`+`, `#`) catch which of six topics |
| 3 | [QoS 0, 1 and 2](../lessons/03_qos.md) | the real packet exchange per QoS, QoS downgrade, a QoS 1 message delivered twice |
| 4 | [Retained messages](../lessons/04_retained.md) | late subscribers getting the last known value, and deleting it |
| 5 | [Last will and testament](../lessons/05_last_will.md) | the broker announcing a client that vanished, via keep-alive |
| 6 | [Clean and persistent sessions](../lessons/06_sessions.md) | messages queued for an offline client, and what a clean start forgets |
| 7 | [MQTT 5: user properties](../lessons/07_user_properties.md) | content type and header-like metadata riding along with a message |
| 8 | [MQTT 5: message expiry](../lessons/08_message_expiry.md) | a stale offer disappearing from the broker |
| 9 | [MQTT 5: shared subscriptions](../lessons/09_shared_subscriptions.md) | three workers splitting nine jobs |
| 10 | [MQTT 5: request / response](../lessons/10_request_response.md) | response topic and correlation data pairing answers with questions |

This is lesson 3 tracing the packets of each QoS level, from
`docker compose run --rm course 3`:

```text
2. QoS 1: at least once
   publisher <-> broker    >> PUBLISH (qos 1, id 2)   << PUBACK (id 2)
   broker <-> subscriber   << PUBLISH (qos 1, id 1)   >> PUBACK (id 1)
   [ok] subscriber got 'reading #2' with QoS 1

3. QoS 2: exactly once
   publisher <-> broker    >> PUBLISH (qos 2, id 3)   << PUBREC (id 3)   >> PUBREL (id 3)   << PUBCOMP (id 3)
   broker <-> subscriber   << PUBLISH (qos 2, id 2)   >> PUBREC (id 2)   << PUBREL (id 2)   >> PUBCOMP (id 2)
   [ok] subscriber got 'reading #3' with QoS 2
```

The lessons live in [`lessons/`](../lessons). The repo is mounted into the
container, so you can edit a lesson and run it again without rebuilding.

## How it fits together

```mermaid
flowchart LR
    subgraph compose["docker compose (project mqtt-course)"]
        broker["broker<br/>Mosquitto 2.1<br/>login required"]
        course["course<br/>python -m lessons N"]
        python["python<br/>examples, pytest"]
    end
    env[(course.env<br/>demo account)] -.-> broker
    env -.-> course
    env -.-> python
    course -- "MQTT 5, broker:1883" --> broker
    python -- "broker:1883" --> broker
    host["your machine<br/>Python, MQTT tools"] -- "localhost:1883" --> broker
```

- **broker** runs `eclipse-mosquitto:2.1.2-alpine` with
  [`broker/mosquitto.conf`](../broker/mosquitto.conf). On start,
  [`broker/start.sh`](../broker/start.sh) turns the demo account in
  [`course.env`](../course.env) (`student` / `learn-mqtt`) into a hashed password
  file.
- **course** runs the lessons and **python** runs any other script. Both
  use the same small image ([`Dockerfile`](../Dockerfile)) and get the broker
  address and account from compose.
- Port 1883 is published on your machine too, so local tools can connect. If
  1883 is already taken, start the broker with
  `MQTT_HOST_PORT=1884 docker compose up -d broker` and give local Python
  `MQTT_PORT=1884`.

### Why the broker asks for a password

Mosquitto 2.0 became secure by default. As soon as a config file defines a
`listener`, anonymous clients are refused unless you set
`allow_anonymous true`. Before 2.0, a fresh install accepted anyone on any
network interface, and internet scans kept finding open brokers that leaked
whatever passed through them. The course keeps the safe default and logs in
with a demo account; [lesson 1](../lessons/01_connect.md) shows what the broker
says to strangers.
