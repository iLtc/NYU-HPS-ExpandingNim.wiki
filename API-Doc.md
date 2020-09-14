# Base URL

`https://expanding-nim.herokuapp.com`

# Create New Session

## HTTP Request

`POST /sessions.json`

## Parameters

| Name   | Type    | Required | Description               |
|--------|---------|----------|---------------------------|
| name   | String  | Yes      | Player A's name           |
| stones | Integer | Yes      | Number of stones to start |

## Example Request

```bash
curl -H "Content-Type: application/json" \
     -d '{"name": "Alan", "stones": 100}' \
     -X POST https://expanding-nim.herokuapp.com/sessions.json
```

## Successful Response

```json
{
    "status": "success",
    "game_status": "wait_for_b_join",
    "session_id": 10,
    "token": "1436b2d1c6d981b693508da9ef78bd2d"
}
```

## Notes

- The player who creates a new session will always be the first player (`Player A`) in the game.
- The `token` will only be shown once. If you lost it, you need to start a new session.

# Join A Session

## HTTP Request

`POST /sessions/[session-id]/join.json`

## Parameters

| Name   | Type    | Required | Description                                  |
|--------|---------|----------|----------------------------------------------|
| id     | Integer | Yes      | The id of the session that you want to join. |
| name   | String  | Yes      | Player B's name                              |

## Example Request

```bash
curl -H "Content-Type: application/json" \
     -d '{"id": 10, "name": "Bob"}' \
     -X POST https://expanding-nim.herokuapp.com/sessions/join.json
```

## Successful Response

```json
{
    "status": "success",
    "game_status": "wait_for_a_move",
    "session_id": 10,
    "token": "519c718c979c7b2fd2dbca26e2496735"
}
```