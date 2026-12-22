[Back to the README](../README.md)

# The original example: a publisher and a background subscriber

[`mqttUtils/`](../mqttUtils) has the two classes the repo started with:

- `MqttSender(topic, hostname, port=1883)` sends any Python object (a dict,
  a list, bytes, a NumPy array) to one topic with `send(data)`.
- `MqttSubscriber(host, topics, port=1883)` connects, subscribes to a list of
  topics, and prints every message. Call `client.loop_start()` and it listens
  on a background thread while your program does other things.

Both take optional `username=` and `password=` keyword arguments.

Run them against the course broker, the subscriber in one terminal:

```console
$ docker compose run --rm python example_subscriber.py
Connected with result code 0
Subscribed to yoo, yee
```

and the sender in another:

```console
$ docker compose run --rm python example_send.py
Sent 4 messages to broker:1883 as 'student'
```

The subscriber prints what arrived; stop it with Ctrl+C:

```text
yee {'test1': 1234, 'test2': 'yee'}
yoo 1234
yoo b'ABCDEFG'
yoo ['1', 'a', 'b']
Exit!
```

With Python on your own machine, the examples use the same course broker on
`localhost:1883`, logging in with the demo account from `course.env`:

```console
$ pip install -r requirements.txt
$ docker compose up -d --wait broker
$ python example_subscriber.py
$ python example_send.py   # in a second terminal
Sent 4 messages to localhost:1883 as 'student'
```

To use another broker, set `MQTT_HOST`, plus `MQTT_PORT`, `MQTT_USERNAME` and
`MQTT_PASSWORD` if it needs them. Once `MQTT_HOST` is set, the demo account
stays home: it is only sent to the default broker. For example, Eclipse's
public test broker needs no login, and everyone there can read everything:

```bash
MQTT_HOST=test.mosquitto.org python example_subscriber.py
```

Before 2026-11 the examples used `test.mosquitto.org` by default. Some
networks block outgoing port 1883, and anyone can publish to a public topic,
so they now default to the local broker.

If no broker answers, the examples say so instead of printing a traceback:

```console
$ python example_send.py
Can't reach an MQTT broker at localhost:1883 ([Errno 111] Connection refused).
Is the broker running? The course broker starts with:  docker compose up -d --wait broker
```

In your own code:

```python
from mqttUtils import MqttSender, MqttSubscriber

subscriber = MqttSubscriber("localhost", ["sensors/#"], username="student", password="learn-mqtt")
subscriber.client.loop_start()  # listen in the background

MqttSender("sensors/kitchen", "localhost", username="student", password="learn-mqtt").send({"temp": 21.5})
```

## A word on pickle

The classes use Python's pickle format, so any object survives the trip. But
unpickling can run code, and on a shared broker anyone may publish to your
topic. So the subscriber only rebuilds plain data: built-in types and NumPy
arrays. Anything else is skipped with a message instead of running. If you
control every sender and need more types, override `MqttSubscriber.decode()`
(see [`mqttUtils/serialization.py`](../mqttUtils/serialization.py)). To talk to
programs in other languages, send JSON instead, as lesson 7 does.
