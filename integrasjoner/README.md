# Integrasjonene

Hvert system Neo kobles til hos kunden (Altinn, arkivet, KS Fiks …) har en mappe her, og det har også hver utsteder av
klientene integrasjonene logger inn med (Maskinporten, kundens Entra ID). Mappa har navnet på pluginen til systemet
eller utstederen. Hvordan de settes opp, er likt for alle kunder og står i oppskriften i `docs/` i pluginen. Her står
hvor langt denne kunden er kommet i hvert miljø i Neo, med beviset for hvert steg.

Begrepene er Neos egne. Systemet er den eksterne parten. Integrasjonen er Neos kobling til systemet, med typen Neo har;
et system kan ha flere typer. Klientene er identitetene integrasjonen logger inn med, og utstederen er den som utsteder
en klient. En integrasjon kan ha flere klienter, og et system kan utstede klienter selv. Klienten lages før
integrasjonen, fordi integrasjonen trenger den. Begrepene er definert i `docs/modellen.md` i pluginen `forvaltning`.

| Hva | Hvor |
|---|---|
| Stegene hos kunden, med hvem, om agenten eller et menneske gjør dem, og statusen og beviset per miljø i Neo | `integrasjoner/<system>/hos-kunden.md` |
| Det systemet trenger fra Neo, for eksempel Altinn-appen | `integrasjoner/<system>/<navn>/` |
| Verdiene som ikke er hemmelige (klient-ID, scopes, integrasjons-ID, rollen, miljøet, og utstederen når klienten kan ha flere) | `<system>` i `.claude/neo.config.json`, og `<system>.byEnv.<miljø>` for det som er ulikt per miljø |
| Organisasjonen en klient hører til, når den ikke er kundens egen | `organisasjon` på klienten, hos utstederen: `maskinporten.klienter.<navn>.organisasjon` |
| Hemmelighetene | Hvelvet, med faste navn |
| Identitetene for innloggingen i systemene | Personaene i [`test/personaer/`](../test/personaer/README.md) |

Noe annet i mappa til et system er rødt. Lista kunden jobber fra, på tvers av systemene, skrives ut av sjekken
(`sjekk.mjs hos-kunden` i pluginen `forvaltning`), med bare menneskestegene, per miljø (`--miljo sandkasse` gir ett);
den står ikke i repoet.

Hver plugin sier selv hva den er mot Neo, i manifestet sitt (`neo-plugin.json`): hvilke typer et system har, klientene
til hver type med utstederne og scopene, og verdiene og hemmelighetene per type. Hvordan en flyt bruker en integrasjon, står i
mønstrene i `solution` (`11-integrasjoner.md`). Oppsettet gjøres med `/forvaltning:integrasjoner`.

## Det Neo skal ha

Det finnes ikke noe eget format for integrasjonene. Det Neo skal ha, regnes ut av det som står:

- **Integrasjonene og postboksene sandkassen trenger,** av pekerne i `oppsett/`: `ref:integration:<type>/<navn>` og
  `ref:mailbox:<leverandør>/<adresse>`. Navnet på integrasjonen i Neo er nøyaktig det pekeren sier. Integrasjonene er
  per miljø: produksjonen får sine egne.
- **Integrasjonene stegene kaller med uten en peker,** av stegtypene i flytene. Koblingen til integrasjonen settes da
  i organisasjonen (`integrationId: org`). Typen er da i bruk. At en integrasjon av typen finnes i sandkassen, sier ikke
  at steget er koblet til den: `etablert.mjs` viser hvert steg som står ukoblet.
- **Klientene til hver integrasjon,** av manifestet til systemet, med scopene hver klient skal ha. Kan en klient ha
  flere utstedere, sier config-fila hvilken kunden bruker.
- **Verdiene,** av systemets og utstederens del av `.claude/neo.config.json`, med stiene manifestene beskriver. Bare
  typene som er i bruk, teller.
- **Hemmelighetene,** av navnene manifestene sier at typene trenger, i hvelvet.

En type er i bruk når en peker i `oppsett/` viser til den, når et steg i en flyt kaller med den, eller når
config-fila sier det. Innloggingen, provisjoneringen og en postboks ingen flyt sender fra, viser ingen fil, så de sies
under `neo.iBruk`, per slag. En type et steg kaller med, føres ikke der:

```json
"neo": { "iBruk": { "innlogging": ["ENTRA_ID"], "provisjonering": ["SCIM"] } }
```

Slagene er `integrasjoner`, `postbokser`, `innlogging` og `provisjonering`. En integrasjon som skal settes opp før en
flyt viser til den, sies på samme måte. En type som finnes i sandkassen uten å være i bruk, er til informasjon.

`integrasjoner.mjs` i pluginen `forvaltning` holder dette mot sandkassen, config-fila, hvelvet og `hos-kunden.md`, og
sier per system og per utsteder hvorfor det er med, hva som mangler, og neste steg. Den måler ett miljø, sandkassen,
og sier det. En type ingen plugin kjenner, er en gul rad i den samme oversikten: pluginene oppdateres med `/forvaltning:oppdater`.

## Per miljø

Integrasjonene er per miljø i Neo. Et steg som er ferdig i produksjonen, er ikke ferdig i sandkassen, og en verdi fra
det ene miljøet gjelder ikke i det andre.

- **Stegene** står én gang, med statusen og beviset per miljø (`miljo` på steget, under).
- **Verdiene** som er ulike i miljøene, står under `<system>.byEnv.<miljø>`, på samme sti som ellers. Det som står rett
  under `<system>`, gjelder alle miljøene:

  ```json
  "fiks": {
    "klient": "fiks",
    "byEnv": {
      "sandkasse": { "miljo": "test", "integrasjon": "<ID-en i Fiks forvaltning i test>" },
      "produksjon": { "miljo": "produksjon" }
    }
  }
  ```

- **En verdi uten bevis i miljøet er ikke verifisert der.** `integrasjoner.mjs` viser den som «ikke verifisert i
  sandkasse» til et bevis i sandkassen lister stien (`verdier` i beviset). Til da brukes den ikke.

## `hos-kunden.md`

Et steg er et item: `## <id> <tittel>` og en yaml-blokk rett under. Stegene kommer fra oppskriften, med tilgangen
først.

````markdown
## delegering Deleger tilgangen i Altinn til Neo

```yaml
hvem: Hovedadministratoren i Altinn
gjor: menneske             # agent eller menneske
etter: [maskinporten/klient]
miljo:
  sandkasse:
    status: ferdig         # ikke-startet, i-gang, ferdig eller gjelder-ikke
    bevis:
      dato: 2027-01-12
      hvordan: ui          # api, ui, bruker eller kan-ikke
      hva: "Delegeringen til KS står i tilgangsstyringen i tt02"
      org: <id>/<kloning>  # organisasjonen i Neo beviset ble ført i, slik skriptene i forvaltning skriver den ut
      verdier: []          # det som ble lest tilbake i steget: <sti>@<fingeravtrykk>, slik integrasjoner.mjs skriver det
  produksjon:
    status: ikke-startet
```

Det som er spesielt for denne kunden. Fremgangsmåten står i oppskriften.
````

- **`miljo`** har statusen og beviset per miljø i Neo (`sandkasse`, `produksjon`). Et miljø som ikke står der, er ikke
  startet, og et steg uten `miljo` er ikke startet noe sted. `gjelder-ikke` er for et steg miljøet ikke trenger, med
  `hvorfor`: `sandkasse: { status: gjelder-ikke, hvorfor: "Piloten bruker en syntetisk virksomhet i test" }`. Det teller
  som unnagjort for `etter`.
- **`hvem`** er rollen hos kunden som gjør steget, eller som agenten logger inn som. Ikke et navn.
- **`gjor`** sier hvem som gjør steget: `agent` (i nettleseren eller med API) eller `menneske` (en ekte identitet, en
  hemmelighet eller et ja). Hvem som logger inn, følger identiteten i personaen, slik «Innloggingen i et system» i
  `docs/oppsettet.md` i pluginen `forvaltning` sier. Lista kunden jobber fra, viser bare `menneske`. Et steg uten
  `gjor` står i lista, og er gult.
- **`etter`** er stegene som må være ferdige først: `<id>` i samme mappe, eller `<mappe>/<id>` i en annen, for
  eksempel fra systemet til utstederen av klienten. De finnes.
- **`bevis`** viser at steget er gjort, og står når steget er verifisert. `dato` er dagen det ble verifisert. `hvordan`
  er `api` (et kall eller en kommando), `ui` (agenten leste siden), `bruker` (brukeren så det i UI og svarte) eller
  `kan-ikke` (steget kan ikke verifiseres). `hva` sier hva som ble sjekket, og svaret, eller hvorfor det ikke kan
  verifiseres. `verdier` er stiene i config-fila som ble lest tilbake fra systemet i steget, uten
  `byEnv` og med fingeravtrykket av verdien (`maskinporten.klienter.fiks.clientId@3f2a9c41d07b`), slik
  `integrasjoner.mjs` skriver dem ut. Endres verdien etterpå, gjelder ikke beviset for den. `org` er organisasjonen i Neo
  beviset ble ført i, med kloningen sandkassen er laget av. Et bevis med en annen `org`, eller uten, gjelder ikke:
  sandkassen kan være laget på nytt siden. En evne på en integrasjon trenger ikke et bevis: Neo måler den, og
  `etablert.mjs` i pluginen `forvaltning` leser svaret.
- **Ferdig uten bevis er gult** (⚠️) i sjekken og i `integrasjoner.mjs`, og er neste steg til beviset er ført. Hvordan
  et steg verifiseres, står i README-en til pluginen `solution`, under «Løkka».
- **Formen fra før statusen ble per miljø** (`status` og `bevis` rett på steget, uten `miljo`) leses fortsatt, og er
  gul: den sier ikke hvilket miljø den gjelder. Flytt `status` og `bevis` inn under miljøet beviset er fra.

## Nøklene

Nøklene ligger bare i hvelvet til den som eier dem (kundens for kundens systemer). Config-fila sier bare hvilket hvelv
(`"hvelv": "kv-kunde"`), og pluginene bestemmer navnene, i formen `<system>--<navn>`: `fiks--integrasjon-passord`,
`neo--sandkasse-klient`. README-en til hver plugin sier hvilke den bruker.

- **Ingen referanser i repoet.** Ingen `hemmeligheter`, `$env` eller `kilde` i config-fila.
- **Et menneske legger dem inn.** `/forvaltning:nokler` viser hva pluginene som er på, trenger, og om det står i
  hvelvet. Når et system viser en hemmelighet, gjelder regelen i `docs/hvelvet.md` i pluginen `forvaltning`, under
  «Når et system viser en hemmelighet».
- **Skriptene henter nøkkelen fra hvelvet for kjøringen,** med personens egen innlogging, og ingen kopi lagres lokalt.
  I en jobb i GitHub har jobbens hemmeligheter de samme navnene, med store bokstaver og `_`.
- **Klienter, sertifikater, kontoer og delegeringer** hører til kunden, og lages i kundens navn.

Sjekken stopper et steg uten `hvem`, en `miljo` med et miljø Neo ikke har eller en ugyldig `status`, `gjelder-ikke`
uten `hvorfor`, `status` eller `bevis` rett på steget sammen med `miljo`, en `gjor` som ikke er `agent` eller
`menneske`, en id som er brukt før, en `etter` som ikke finnes, et `bevis` uten `dato`, gyldig `hvordan` eller `hva`,
`byEnv` med et miljø Neo ikke har, en referanse eller
`hemmeligheter` i config-fila, en hemmelighet med verdi i config-fila eller i hvilken som helst YAML-fil i
`integrasjoner/`, og en `hemmeligheter.yaml`. Et steg som er ferdig uten bevis, eller som mangler `gjor`, er gult, og
det er også formen uten `miljo`.
