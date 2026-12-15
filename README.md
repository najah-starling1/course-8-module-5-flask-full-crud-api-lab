# Event API (Flask Full CRUD)

## Purpose

A small REST API for managing events. Events are stored in an in-memory list of `Event`
objects, so data resets whenever the server restarts. All responses are JSON.

## Setup and run

```bash
pipenv install
pipenv shell
python app.py
```

The server runs at `http://localhost:5000`. Run the tests with `pytest`.

## Routes

| Method | Route | Description | Success | Errors |
|--------|-------|-------------|---------|--------|
| GET | `/` | Welcome message | 200 | |
| GET | `/events` | List all events | 200 | |
| POST | `/events` | Create an event. Body: `{"title": "..."}` | 201 | 400 if title is missing |
| PATCH | `/events/<id>` | Update an event's title. Body: `{"title": "..."}` | 200 | 400 if title is missing, 404 if not found |
| DELETE | `/events/<id>` | Delete an event | 204 (no body) | 404 if not found |

Errors look like `{"error": "message"}`.

## Examples

**GET /**
```json
{ "message": "Welcome to the Event API!" }
```

**GET /events**
```json
[
  { "id": 1, "title": "Tech Meetup" },
  { "id": 2, "title": "Python Workshop" }
]
```

**POST /events** with `{ "title": "Hackathon" }` returns `201`:
```json
{ "id": 3, "title": "Hackathon" }
```

**PATCH /events/1** with `{ "title": "Hackathon 2025" }` returns `200`:
```json
{ "id": 1, "title": "Hackathon 2025" }
```

**DELETE /events/2** returns `204` with an empty body.

**PATCH /events/99** returns `404`:
```json
{ "error": "Event not found" }
```
