# ISBN STATUS API
API che permette di ottenere lo stato dei codici ISBN acquistati da un Marchio.
## Endpoint
L'endpoint della API è 
`https://areariservata.isbn.it/isbn/api/isbn-status`
## Autenticazione
La API è sotto basic authentication. Le credenziali sono le stesse utilizzabili per accedere all'area riservata della Piattaforma ISBN. 
## Autorizzazione
Le regole di autorizzazione sono le stesse in vigore sulla Piattaforma ISBN, cioè un Marchio ha visibilità solamente sui propri prefissi ISBN.
## Metodo
LA API accetta una HTTP Request GET con i parametri indicati nel paragrafo [Parametri](#parametri).
## Parametri
L'unico parametro accettato della API è obbligatorio ed è il seguente.

| Parametro | Tipo | Case sensitive | Matching parziale | Descrizione | Esempi |
| --- | --- | --- | --- | --- | --- |
| `prefix` | string | NO | NO | prefisso ISBN, nella forma con trattini | `prefix=978-88-99630` |

## Esempio di richiesta
Ecco alcuni esempi di richieste:
- ottenere lo stato di tutti i codici ISBN con prefisso 978-88-99630

`https://areariservata.isbn.it/isbn/api/isbn-status?prefix=978-88-99630`

## Formato Risposta
Il formato della risposta è `application/json`.

## Risposta
La risposta conterrà 0 o più record, ognuno con i seguenti campi:
| Campo | Tipo | Può essere nullo | Descrizione | Esempio |
| --- | --- | --- | --- | --- |
| isbn | string | NO | codice ISBN (senza trattini) | `9788899630256` |
| status | [enum](#isbn-status) |  NO | stato del codice ISBN | `REGISTERED` |
| title | string | SI | titolo della pubblicazione associata al codice ISBN | `Rapporto sullo stato dell'editoria in Italia 2013` |

I record vengono restituiti ordinati per `isbn` crescenti.

### Esempio di risposta in json
La risposta in formato json è composta da un array contenente da 0 a n oggetti, ognuno dei quali rappresenta lo stato di un codice ISBN.

Questo è un esempio di risposta in formato json contenente una due codici ISBN:
```json
[
{
  "isbn": "9788899630256",
  "status": "REGISTERED",
  "title": "Rapporto sullo stato dell'editoria in Italia 2013",
},
{
  "isbn": "9788899630768",
  "status": "FREE",
  "title": null,
}
]
```

## Liste Codici
### ISBN Status
I valori ammessi per il campo `status` sono:
| Codice | Label | Descrizione |
| --- | --- | --- |
| `E_PUB` | EPUB2 | |
| `E_PUB3` | EPUB3 | |

## HTTP Status Code
I possibili HTTP Status Code della risposta sono:
| Code | Label | Descrizione |
| --- | --- | --- |
| `200` | OK | se la richiesta è stata elaborata |
| `400` | Bad Request | se la HTTP Request non è valida (es. non viene indicato il parametro prefix o il valore di prefix è senza trattini) |
| `401` | Unauthorized | se le credenziali non sono corrette oppure l'utente non è associato al prefisso indicato nel parametro prefix |
| `500` | Internal Server Error | se non è possibile elaborare la HTTP Request a causa di un errore interno della API | 
