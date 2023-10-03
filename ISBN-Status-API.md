# ISBN STATUS API
API che permette di ottenere lo stato dei codici ISBN ottenuti da un Marchio editoriale di un determinato editore.

Alcune note importanti:
* se l'editore ha scelto di calcolare autonomamente i codici vengono restituiti solo i codici ISBN in lavorazione o registrati, non quelli liberi;
* se l'editore ha dato l'incarico all'Agenzia ISBN di calcolare i codici vengono restituiti i codici ISBN liberi solamente dei lotti già acquistati;
* l'indicizzazione dei titoli avviene durante la notte: è quindi possibile che lo stato dei codici ISBN registrati nelle ultime 24 ore non sia aggiornato.

## Endpoint
L'endpoint della API è 
`https://areariservata.isbn.it/isbn/api/isbn-status`.
## Autenticazione
La API è sotto basic authentication. Le credenziali sono le stesse utilizzabili per accedere all'area riservata della Piattaforma ISBN. 
## Autorizzazione
Le regole di autorizzazione sono le stesse in vigore per la Piattaforma ISBN, cioè un Marchio editoriale ha visibilità solamente sui propri prefissi ISBN.
## Metodo
La API accetta una HTTP Request GET con il parametro indicato nel paragrafo [Parametri](#parametri).
## Parametri
L'unico parametro, obbligatorio, accettato della API è:

| Parametro | Tipo | Case sensitive | Matching parziale | Descrizione | Esempio |
| --- | --- | --- | --- | --- | --- |
| `prefix` | string | NO | NO | prefisso ISBN, nella forma con trattini | `prefix=978-88-99630` |

## Esempio di richiesta
Per ottenere lo stato di tutti i codici ISBN con prefisso 978-88-99630 bisogna interrogare la API nel seguente modo:

`https://areariservata.isbn.it/isbn/api/isbn-status?prefix=978-88-99630`

## Formato Risposta
Il MIME type della risposta è `application/json`.

## Risposta
La risposta è composta da un array json contenente da 0 a n oggetti, ognuno dei quali rappresenta lo stato di un codice ISBN.

Ogni oggetto json (record) è composto dai seguenti campi:
| Campo | Tipo | Può essere nullo | Descrizione | Esempio |
| --- | --- | --- | --- | --- |
| isbn | string | NO | il codice ISBN (senza trattini) | `9788899630256` |
| status | [enum](#isbn-status) |  NO | lo stato del codice ISBN | `REGISTERED` |
| title | string | SI | il titolo della pubblicazione (come risulta dalla scheda titolo) | `Rapporto sullo stato dell'editoria in Italia 2013` |
| format | [enum](#formati) |  NO | il formato della pubblicazione | `DIGITAL` |

I record vengono restituiti ordinati per `isbn` crescenti.

### Esempio di risposta
Questo è un esempio di risposta contenente due codici ISBN:
```json
[
{
  "isbn": "9788899630256",
  "status": "REGISTERED",
  "title": "Rapporto sullo stato dell'editoria in Italia 2013",
  "format": "DIGITAL"
},
{
  "isbn": "9788899630768",
  "status": "FREE",
  "title": null,
  "format": "NOT_PROVIDED"
}
]
```

## Liste Codici
### ISBN Status
I valori ammessi per il campo `status` sono:
| Codice | Label | Descrizione |
| --- | --- | --- |
| `REGISTERED` | registrato | se il codice ISBN risulta essere stato registrato |
| `ON_WORK` | in lavorazione | se esiste una scheda in lavorazione nella Piattaforma ISBN |
| `FREE` | libero | se il codice ISBN non è in lavorazione né registrato |

### Formati
I valori ammessi per il campo `format` sono:
| Codice | Label | Descrizione |
| --- | --- | --- |
| `PAPER` | cartaceo | se la pubblicazione è un libro cartaceo o un audiolibro (supporto fisico) |
| `DIGITAL` | digitale | se la pubblicazione è un ebook o un audiolibro (digitale) |
| `NOT_PROVIDED` | non disponibile | se il formato della pubblicazione non è disponibile |

## HTTP Status Code
I possibili HTTP Status Code della risposta sono:
| Code | Label | Descrizione |
| --- | --- | --- |
| `200` | OK | se la richiesta è stata elaborata |
| `400` | Bad Request | se la HTTP Request non è valida (es. non viene indicato il parametro `prefix` o il valore di `prefix` è senza trattini) |
| `401` | Unauthorized | se le credenziali non sono corrette oppure l'utente non è associato al prefisso indicato nel parametro `prefix` |
| `500` | Internal Server Error | se non è possibile elaborare la HTTP Request a causa di un errore interno della API | 
