<p align="center">
  <img src="docs/images/cover.png" alt="MQTT, hands-on: 10 runnable lessons with Python, paho-mqtt 2 and a real Mosquitto 2 broker" width="100%">
</p>

# MQTT Subscriber and Publisher, hands-on

[![CI](https://github.com/NatLee/mqtt-subscriber-and-publisher/actions/workflows/ci.yml/badge.svg)](https://github.com/NatLee/mqtt-subscriber-and-publisher/actions/workflows/ci.yml)
![Python 3.10–3.14](https://img.shields.io/badge/python-3.10%E2%80%933.14-3776ab)
![paho-mqtt 2](https://img.shields.io/badge/paho--mqtt-2.x-660066)
![Mosquitto 2.1](https://img.shields.io/badge/broker-Mosquitto%202.1-3c5280)
![MQTT 3.1.1 and 5](https://img.shields.io/badge/MQTT-3.1.1%20%7C%205-34d399)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Learn MQTT by running it. This repo started as a small Python example, a
publisher and a background subscriber, and that example is still here. Around
it is now a hands-on course: a real Mosquitto 2 broker in Docker Compose, with
login turned on, and ten short lessons from topics and QoS to MQTT 5 shared
subscriptions. Each lesson is one command. It prints what happens packet by
packet, explains itself with a sequence diagram, and has a test that checks it
against the broker on every push.

## MQTT in 30 seconds

MQTT is a publish/subscribe protocol for small devices and flaky networks.
Clients never talk to each other directly. They connect to a **broker**,
**publish** messages to named **topics**, and **subscribe** to the topics they
care about. The broker passes each message to every matching subscriber.

```mermaid
flowchart LR
    S1[temperature sensor] -- "PUBLISH home/kitchen/temperature" --> B((broker))
    S2[door sensor] -- "PUBLISH home/garage/door/state" --> B
    B -- "matches home/+/temperature" --> D[dashboard]
    B -- "matches home/#35;" --> L[logger]
```

Publishers don't know who listens, and subscribers don't know who publishes.
The lessons show what that buys you, and where its sharp edges are.

## Quick start

You need Docker with Compose v2. Nothing else: Python runs in a container.

```bash
git clone https://github.com/NatLee/mqtt-subscriber-and-publisher.git
cd mqtt-subscriber-and-publisher
docker compose run --rm course       # lists the lessons
docker compose run --rm course 3     # runs lesson 3; "all" runs every one
docker compose down                  # stops the broker
```

## Lessons

| # | Lesson | You'll see |
|---|---|---|
| 1 | [Connect and log in](lessons/01_connect.md) | Mosquitto 2 refusing anonymous clients |
| 2 | [Topics and wildcards](lessons/02_topics.md) | which filters (`+`, `#`) catch which topics |
| 3 | [QoS 0, 1 and 2](lessons/03_qos.md) | the real packet exchange at each level |
| 4 | [Retained messages](lessons/04_retained.md) | late subscribers getting the last known value |
| 5 | [Last will and testament](lessons/05_last_will.md) | the broker announcing a client that vanished |
| 6 | [Clean and persistent sessions](lessons/06_sessions.md) | messages queued for an offline client |
| 7 | [MQTT 5: user properties](lessons/07_user_properties.md) | metadata riding along with a message |
| 8 | [MQTT 5: message expiry](lessons/08_message_expiry.md) | a stale offer disappearing from the broker |
| 9 | [MQTT 5: shared subscriptions](lessons/09_shared_subscriptions.md) | three workers splitting nine jobs |
| 10 | [MQTT 5: request / response](lessons/10_request_response.md) | pairing answers with questions |

## Documentation

| Page | What's in it |
|---|---|
| [About the course](docs/course.md) | What a lesson prints, how the containers fit together, why the broker asks for a password |
| [The original example](docs/original-example.md) | The publisher and background subscriber this repo started with |
| [Development](docs/development.md) | Running it with your own Python, tests, project layout |

## License

[MIT](LICENSE)
