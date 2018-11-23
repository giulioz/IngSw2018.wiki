Tutte le richieste vogliono il token di autenticazione come Bearer Token, altrimenti ritornano 403.

## Data

### GET /intrusions

Ritorna lo storico di tutte le intrusioni. Imposta quelle restitute come lette.

**Response:** JSON
```json
[
  {
    "id": 0,
    "date": 1542913758,
    "notified": false
  }
]
```

### GET /intrusions/unread

Ritorna le intrusioni non ancora lette. Imposta quelle restitute come lette.

**Response:** JSON (vedi sopra)

### GET /intrusions/time/:start/:end

Ritorna lo storico delle intrusioni in un certo rango di tempo (specificato come secondi timestamp). Imposta quelle restitute come lette.

**Response:** JSON (vedi sopra)

### GET /intrusions/:id/shoot

Ritorna la foto relativa ad una certa intrusione.

**Response:** JPEG binary

## Hardware

### GET /shoot

Ritorna un frame preso dalla videocamera.

**Response:** JPEG binary

### POST /move/left

Gira il robot a sinistra.

**Body:** nessuno

**Response:** nessuno

### POST /move/right

Gira il robot a destra.

**Body:** nessuno

**Response:** nessuno

## Authentication

### POST /pair

Richiede un nuovo token per l'autenticazione.

**Body:** JSON

```json
{
  "clientKey": "ABCD",
  "pairKey": "1234"
}
```

**Response:** stringa JSON in caso positivo, HTTP 403 in caso di codice errato

## Misc

### GET /info

Ritorna informazioni sul robot.

**Response:** stringa JSON
