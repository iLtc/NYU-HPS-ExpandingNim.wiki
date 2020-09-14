## Download

You can download the Python client from [here](https://raw.githubusercontent.com/iLtc/NYU-HPS-ExpandingNim/master/clients/client.py). The client is writing in Python 3.

## Libraries

### Requests

The Python client needs a Python HTTP library called `Requests`. Please follow the instruction [here](https://requests.readthedocs.io/en/master/user/install/) to install it.

## Usage

```bash
python client.py --name NAME [--stones INIT_STONES] [--id SESSION_ID] [--url BASE_URL] [--auto]
```

### Parameters

| Name        | Type    | Required | Description                                                                  |
|-------------|---------|----------|------------------------------------------------------------------------------|
| NAME        | String  | Yes      | Player's name                                                                |
| INIT_STONES | Integer | No       | Number of stones to start                                                    |
| SESSION_ID  | Integer | No       | The id of the session that you want to join                                  |
| BASE_URL    | String  | No       | If you run the server on your local machine, please change the base url here |
| auto        |         | No       | Play the game automatically                                                  |

To start a new session:

```bash
python client.py --name NAME --stones INIT_STONES [--url BASE_URL] [--auto]
```

To join a session:

```bash
python client.py --name NAME [--id SESSION_ID] [--url BASE_URL] [--auto]
```