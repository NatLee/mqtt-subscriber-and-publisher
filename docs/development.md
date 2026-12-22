[Back to the README](../README.md)

# Development

## Run it with your own Python

The lessons and tests also run on Python 3.10 or newer on your machine. Like
the examples, they find the broker on `localhost:1883` and read the demo
account from `course.env`:

```bash
pip install -r requirements-dev.txt
docker compose up -d --wait broker
python -m lessons 3
pytest
```

## Tests

Every lesson has a test in [`tests/`](../tests) that runs it against the broker
and checks what it observed: the packet sequence of each QoS level, the retain
flags, which sensor's will was published, and so on. The original example has
end-to-end tests too.

```console
$ docker compose run --rm python -m pytest -q
......................s..........................................        [100%]
64 passed, 1 skipped in 23.10s
```

The skipped test checks that the examples find the broker on `localhost` with
no settings at all. Inside the container the broker isn't on `localhost`, so
that test runs with your own Python instead.

[CI](../.github/workflows/ci.yml) runs the suite in Docker Compose, runs every
lesson with `docker compose run --rm course all`, and runs the tests again on
Python 3.10 and 3.14 outside Docker, where all 65 run.

## Project layout

```text
broker/            Mosquitto config and the start script that creates the password file
lessons/           the course: NN_topic.py (code) + NN_topic.md (explanation) per lesson
mqttUtils/         the original MqttSender / MqttSubscriber, plus settings and safe pickle
tests/             pytest suite, one file per lesson
example_send.py    the original publisher example
example_subscriber.py   the original background subscriber example
compose.yaml       broker + Python containers
course.env         demo account shared by the broker and the clients
```
