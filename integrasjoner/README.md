# Integrasjonene

Hvert system Neo kobles til hos kunden (Altinn, arkivet, KS Fiks …) har en mappe her, og det har også hver utsteder av
klientene integrasjonene logger inn med (Maskinporten, kundens Entra ID). Mappa har navnet på pluginen til systemet
eller utstederen. Hvordan de settes opp, er likt for alle kunder og står i oppskriften i `docs/` i pluginen. Her står
hvor langt denne kunden er kommet, med beviset for hvert steg.

Begrepene er Neos egne. Systemet er den eksterne parten. Integrasjonen er Neos kobling til systemet, med typen Neo har;
et system kan ha flere typer. Klientene er identitetene integrasjonen logger inn med, og utstederen er den som utsteder
en klient. En integrasjon kan ha flere klienter, og et system kan utstede klienter selv. Klienten lages før
integrasjonen, fordi integrasjonen trenger den. Begrepene er definert i `docs/modellen.md` i pluginen `forvaltning`.

| Hva | Hvor |
|---|---|
| Stegene hos kunden, med status, hvem, om agenten eller et menneske gjør dem, og beviset | `integrasjoner/<system>/hos-kunden.md` |
| Det systemet trenger fra Neo, for eksempel Altinn-appen | `integrasjoner/<system>/<navn>/` |
| Verdiene som ikke er hemmelige (klient-ID, scopes, integrasjons-ID, rollen, miljøet, og utstederen når klienten kan ha flere) | `<system>` i `.claude/neo.config.json` |
| Hemmelighetene | Hvelvet, med faste navn |
| Identitetene for innloggingen i systemene | Personaene i [`test/personaer/`](../test/personaer/README.md) |

Noe annet i mappa til et system er rødt. Lista kunden jobber fra, på tvers av systemene, skrives ut av sjekken
(`sjekk.mjs hos-kunden` i pluginen `forvaltning`), med bare menneskestegene; den står ikke i repoet.

Hver plugin sier selv hva den er mot Neo, i manifestet sitt (`neo-plugin.json`): hvilke typer et system har, klientene
til hver type med utstederne og scopene, og verdiene og hemmelighetene per type. Hvordan en flyt bruker en integrasjon, står i
mønstrene i `solution` (`11-integrasjoner.md`). Oppsettet gjøres med `/forvaltning:integrasjoner`.

## Det Neo skal ha

Det finnes ikke noe eget format for integrasjonene. Det Neo skal ha, regnes ut av det som står:

- **Integrasjonene og postboksene sandkassen trenger,** av pekerne i `oppsett/`: `ref:integration:<type>/<navn>` og
  `ref:mailbox:<leverandør>/<adresse>`. Navnet på integrasjonen i Neo er nøyaktig det pekeren sier. Integrasjonene er
  per miljø: produksjonen får sine egne.
- **Klientene til hver integrasjon,** av manifestet til systemet, med scopene hver klient skal ha. Kan en klient ha
  flere utstedere, sier config-fila hvilken kunden bruker.
- **Verdiene,** av systemets og utstederens del av `.claude/neo.config.json`, med stiene manifestene beskriver. Bare
  typene som er i bruk, teller.
- **Hemmelighetene,** av navnene manifestene sier at typene trenger, i hvelvet.

En type er i bruk når en peker i `oppsett/` viser til den, eller når config-fila sier det. Innloggingen,
provisjoneringen og en postboks ingen flyt sender fra, har ingen peker, så de sies under `neo.iBruk`, per slag:

```json
"neo": { "iBruk": { "innlogging": ["ENTRA_ID"], "provisjonering": ["SCIM"] } }
```

Slagene er `integrasjoner`, `postbokser`, `innlogging` og `provisjonering`. En integrasjon som skal settes opp før en
flyt viser til den, sies på samme måte. En type som finnes i sandkassen uten å være i bruk, er til informasjon.

`integrasjoner.mjs` i pluginen `forvaltning` holder dette mot sandkassen, config-fila, hvelvet og `hos-kunden.md`, og
sier per system og per utsteder hva som mangler og neste steg. Trappa viser det samme i trinn 7. En type ingen plugin
kjenner, er en gul rad: pluginene oppdateres med `/forvaltning:oppdater`.

## `hos-kunden.md`

Et steg er et item: `## <id> <tittel>` og en yaml-blokk rett under. Stegene kommer fra oppskriften, med tilgangen
først.

````markdown
## delegering Deleger tilgangen i Altinn til Neo

```yaml
status: ferdig             # ikke-startet, i-gang eller ferdig
hvem: Hovedadministratoren i Altinn
gjor: menneske             # agent eller menneske
etter: [maskinporten/klient]
bevis:
  dato: 2027-01-12
  hvordan: ui              # api, ui, bruker eller kan-ikke
  hva: "Delegeringen til KS står i tilgangsstyringen i tt02"
```

Det som er spesielt for denne kunden. Fremgangsmåten står i oppskriften.
````

- **`hvem`** er rollen hos kunden som gjør steget, eller som agenten logger inn som. Ikke et navn.
- **`gjor`** sier hvem som gjør steget: `agent` (i nettleseren med innloggingen til `hvem`, eller med API) eller
  `menneske` (en ekte identitet, en hemmelighet eller et ja). Lista kunden jobber fra, viser bare `menneske`. Et steg
  uten `gjor` står i lista, og er gult.
- **`etter`** er stegene som må være ferdige først: `<id>` i samme mappe, eller `<mappe>/<id>` i en annen, for
  eksempel fra systemet til utstederen av klienten. De finnes.
- **`bevis`** viser at steget er gjort, og står når steget er verifisert. `dato` er dagen det ble verifisert. `hvordan`
  er `api` (et kall eller en kommando), `ui` (agenten leste siden), `bruker` (brukeren så det i UI og svarte) eller
  `kan-ikke` (steget kan ikke verifiseres). `hva` sier hva som ble sjekket, og svaret, eller hvorfor det ikke kan
  verifiseres.
- **Ferdig uten bevis er gult** (⚠️) i sjekken, i trappa og i `integrasjoner.mjs`, og er neste steg til beviset er
  ført. Hvordan et steg verifiseres, står i README-en til pluginen `solution`, under «Løkka».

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

Sjekken stopper et steg uten gyldig `status` eller `hvem`, en `gjor` som ikke er `agent` eller `menneske`, en id som
er brukt før, en `etter` som ikke finnes, et `bevis` uten `dato`, gyldig `hvordan` eller `hva`, en referanse eller
`hemmeligheter` i config-fila, en hemmelighet med verdi i config-fila eller i hvilken som helst YAML-fil i
`integrasjoner/`, og en `hemmeligheter.yaml`. Et steg som er ferdig uten bevis, eller som mangler `gjor`, er gult.
