# Topic subscriptions with Flask

Which subscribers would receive a notification about a topic? This small REST API lets you register subscribers, inspect the registry and preview a topic’s recipient list.

## How it works

[main.py](main.py) maps each topic ID to a Python set of subscriber IDs. Subscribing the same ID twice leaves one entry. The notification endpoint returns the matching IDs to the caller. It does not deliver messages to other services.

## Run locally

From the repository root, create a Python 3 virtual environment and activate it. On Windows use `.\.venv\Scripts\Activate.ps1` in PowerShell. On macOS or Linux use `source .venv/bin/activate`.

```sh
python -m venv .venv
# Activate the environment here
python -m pip install Flask
python -m flask --app main run
```

The local base URL is `http://127.0.0.1:5000`. Use JSON with the `Content-Type: application/json` header for POST requests.

## Try a subscription

| Method | Path | JSON body | Expected result |
| --- | --- | --- | --- |
| POST | `/subscribe` | `{"topicId":"reports","subscriberId":"alice"}` | 200, subscription recorded |
| GET | `/subscriptions` | None | 200, registry includes `reports` |
| POST | `/notify` | `{"topicId":"reports"}` | 200, `subscribers` includes `alice` |
| POST | `/unsubscribe` | `{"topicId":"reports","subscriberId":"alice"}` | 200, subscriber removed |

You can import the [Postman collection](Publisher%20Subscriber%20Notification%20System.postman_collection.json). Check the HTTP methods against this table before sending. The saved collection uses GET for all four requests.

## Test the edge cases

1. Subscribe Alice twice. The recipient list should contain her ID once.
2. Send a notification for a topic that has never existed. Expect HTTP 404.
3. Remove the last subscriber and query the topic again. The topic remains with an empty list. A second unsubscribe returns 404.

## Limits

State is local to one process and disappears on restart. Set iteration order can vary. This example has no durable queue, authentication or request schema validation. Use it locally with sample IDs.
