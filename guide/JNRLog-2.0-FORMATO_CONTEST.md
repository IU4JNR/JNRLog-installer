# Il file delle regole: `.jnrcontest`

Versione del formato: **3**. È l'unico formato usato da JNRLog 2.0: per il catalogo compreso nel programma, per le schede lette da una pagina web e per quelle passate da un utente all'altro.

È un file di testo JSON in UTF-8, un contest per file. Si esporta e si importa da **Contest e regole**. Chi lo importa vede la scheda e la conferma prima di usarla. Un file sbagliato viene rifiutato con l'elenco di quello che non va. Un file con `FormatVersion` più alto di quello conosciuto viene rifiutato con l'invito ad aggiornare.

Il file contiene solo regole: nessun nominativo di stazione, nessun log, nessuna impostazione.

## Campi

| Campo | Obbligatorio | Significato |
|---|---|---|
| `Format` | sì | sempre `"JNRLog-contest"` |
| `FormatVersion` | sì | `1`; `2` se la scheda usa il moltiplicatore `letter` o la data settimanale (da JNRLog 2.0 v0.9.2); `3` se usa una delle voci segnate "formato 3" (da v0.9.12). JNRLog lo scrive da solo |
| `Id` | sì | identificativo, fino a 60 caratteri: lettere, cifre, `-` e `_`. Lo stesso `Id` sostituisce la scheda precedente |
| `Name` | sì | nome del contest |
| `CabrilloName` | sì | nome nella riga `CONTEST:` |
| `CabrilloVersion` | no | per esempio `"3.0"` |
| `When` | uno dei due | data che si ripete ogni anno o ogni settimana, vedi sotto |
| `StartUtc`, `EndUtc` | uno dei due | data di una sola edizione, `"2027-02-13T12:00:00Z"` |
| `Bands` | sì | `{ "Name", "LoKHz", "HiKHz" }`; nomi ammessi `160 80 40 20 15 10` |
| `PointsByMode` | sì | i modi ammessi: `"CW"`, `"SSB"`, `"RTTY"` (da JNRLog 2.0 v0.9). Il numero resta 0, i punti stanno in `PointRules` |
| `Exchange` | sì | che cosa manda ogni stazione dopo il rapporto |
| `PointRules` | sì | punti; vale la **prima** regola che va bene |
| `MultRules` | no | moltiplicatori; senza, il punteggio è la somma dei punti |
| `DupeBy` | no | una stazione si lavora una volta per `band-mode`, `band`, `mode` oppure `once` |
| `DupeEvery` | no | formato 3: la stessa stazione si può rifare ogni N minuti, contati dalle 00:00 UTC. `15` = un turno, `1440` = ogni giorno |
| `Dates` | no | formato 3: tutti i turni dell'anno, `[{ "StartUtc", "EndUtc" }]`, al posto di `When` |
| `Sessions` | no | formato 3: i periodi validi se ci sono pause, `[{ "At": 0, "Minutes": 180 }]`, in minuti dall'inizio |
| `PlainCall` | no | formato 3: il proprio nominativo non può avere /P, /QRP e simili |
| `Section` | no | da v1.0: nel Cabrillo `LOCATION` è il codice della sezione ARI, o `NM` |
| `RcvdOnly` | no | formato 3: nel Cabrillo dopo il proprio nominativo va solo il rapporto |
| `Categories` | sì | `Id`, `Name`, `Modes`, `Bands` (vuoto = tutte), `Multi`, `Cab` (righe `CATEGORY-…` del Cabrillo); da v1.5 `Hours`, le ore lavorabili (0 = tutto il contest) |
| `DueHours` | no | da v1.5: entro quante ore dalla fine va mandato il log |
| `OffMinutes`, `OffMax` | no | da v1.5: pausa minima in minuti (30 se manca) e quante pause contano, le più lunghe (0 = tutte) |
| `Overlays`, `OverlayHours` | no | da v1.5: overlay ammessi con il nome del Cabrillo, `["TB-WIRES", "ROOKIE"]`, e quelli con un loro limite, `{ "CLASSIC": 24 }` |
| `Sigle` | se serve | l'elenco delle sigle, una per riga |
| `ListName` | no | come si chiama una sigla: `"provincia"`, `"città PMC"`… |
| `Alias` | no | altri modi di scrivere una sigla: `{ "PEI": "PE" }` |
| `Zone` | no | `"CQ"` oppure `"ITU"` |
| `AllowedEntities` | no | si lavorano solo questi paesi |
| `Sides` | no | `true`: chi sta nei paesi di `AllowedEntities` lavora tutti gli altri (ARRL DX) |
| `Closed` | no | paesi che non si lavorano tra loro |
| `Url`, `Checked`, `Notes` | no | pagina del regolamento, che cosa è stato controllato, cose da ricordare |

I paesi si scrivono con il prefisso principale di cty.dat: `I`, `K`, `VE`, `DL`.

### `When`

`{ "Month": 1, "Weekend": 1, "From": 12, "Hours": 24 }`: primo fine settimana completo di gennaio (sabato e domenica nello stesso mese), dalle 12 UTC del sabato, per 24 ore. `Weekend: -1` è l'ultimo del mese. `From` può essere negativo: `-2` sono le 22 del venerdì. `MinDay` (formato 3): il sabato non viene prima di quel giorno del mese.

`{ "Weekday": 1, "At": "16:30", "Minutes": 60 }`: ogni settimana, il lunedì (1 = lunedì, 7 = domenica) dalle 16:30 UTC per 60 minuti.

### `Exchange`

Lista di `{ "Entities": [...], "Kinds": [...] }`. `Entities` vuoto vale per tutti gli altri paesi e deve esserci. Se `Kinds` ha più voci ne basta una.

| Tipo | Che cosa si scambia |
|---|---|
| `list` | una sigla dell'elenco `Sigle` |
| `zone` | la zona CQ o ITU |
| `serial` | il numero progressivo |
| `power` | la potenza |
| `hq` | la sigla di un'associazione |
| `region` | la regione ITU |
| `text` | un testo libero |
| `member` | formato 3: il numero di socio, con le lettere scritte in `Prefix` (`"Prefix": "MC"` → MC123) |
| `club` | formato 3: nome, club dell'elenco `Sigle` e numero (`GHIS UFT 12`), oppure nome e `NM` |

### `PointRules`

`Points` più le condizioni, tutte facoltative e tutte da rispettare insieme:

| Condizione | Significato |
|---|---|
| `Modes`, `Bands` | solo in questi modi o bande |
| `Rel` | `country` stesso paese (lista WAE), `dxcc` stesso paese DXCC (formato 3), `continent` stesso continente, `other` altro continente, `sea` in mare |
| `Cont` | tutti e due in questo continente |
| `Entities` | paesi del corrispondente |
| `Calls` | formato 3: solo queste stazioni |
| `My`, `NotMy` | paesi in cui devo o non devo essere io |
| `Sent`, `MySent` | tipo di scambio mandato da lui e da me |
| `Same` | `zone` stessa zona, `exch` stesso scambio |

### `MultRules`

`Kind`: `list`, `zone`, `country`, `wae`, `prefix` (prefissi WPX), `hq`, `region`, `letter` (ultima lettera del nominativo, o ultima cifra se finisce con una cifra; prefissi e /P non contano: IK0AER/P vale R, UT/IK3EYU vale U). `Per`: `band-mode`, `band`, `mode`, `once`. `Not` toglie dei paesi; `My` e `NotMy` come sopra. Formato 3: `call` (il nominativo), `member` (il socio), `club`; `Only` tiene solo quei paesi; `Every` fa valere di nuovo lo stesso moltiplicatore ogni N minuti (`1440` = ogni giorno).

## Esempio

```json
{
 "Format": "JNRLog-contest",
 "FormatVersion": 1,
 "Id": "esempio-dx",
 "Name": "Esempio DX Contest",
 "CabrilloName": "ESEMPIO-DX",
 "CabrilloVersion": "3.0",
 "When": { "Month": 2, "Weekend": 2, "From": 12, "Hours": 24 },
 "Bands": [
  { "Name": "80", "LoKHz": 3500, "HiKHz": 3800 },
  { "Name": "40", "LoKHz": 7000, "HiKHz": 7200 }
 ],
 "PointsByMode": { "CW": 0 },
 "Exchange": [ { "Entities": [], "Kinds": ["zone"] } ],
 "PointRules": [
  { "Points": 0, "Rel": "country" },
  { "Points": 1, "Rel": "continent" },
  { "Points": 3 }
 ],
 "MultRules": [
  { "Kind": "zone", "Per": "band" },
  { "Kind": "country", "Per": "band" }
 ],
 "DupeBy": "band",
 "Categories": [
  { "Id": "SO", "Name": "Singolo operatore", "Modes": ["CW"], "Bands": [], "Multi": false,
    "Cab": { "CATEGORY-OPERATOR": "SINGLE-OP", "CATEGORY-BAND": "ALL", "CATEGORY-MODE": "CW" } }
 ]
}
```

I file del catalogo, in `JNRLog/Data/contests`, sono altri esempi completi.

## Che cosa il formato non descrive

Digitali diversi dall'RTTY, scambi di due parti insieme (zona e stato), VHF con punti a chilometro, progressivi separati per banda, regole dei 10 minuti.
