Base URL:  `https://expanding-nim.herokuapp.com`

## Create New Session

### HTTP Request

`POST /sessions.json`

### Parameters

| Name   | Type    | Required | Description               |
|--------|---------|----------|---------------------------|
| name   | String  | Yes      | Player A's name           |
| stones | Integer | Yes      | Number of stones to start |

### Example Request

```bash
curl -H "Content-Type: application/json" \
     -d '{"name":"Alan", "stones": 100}' \
     -X POST https://expanding-nim.herokuapp.com/sessions.json
```

### Successful Response

```json
{
    "status": "success",
    "game_status": "wait_for_b_join",
    "session_id": 10,
    "token": "1436b2d1c6d981b693508da9ef78bd2d"
}
```