# Oppsettet i Neo, som filer

Dette repoet har oppsettet i Neo som filer: løsningene, det som er felles for org-en, og integrasjonene, med kildene og
kravene de bygger på. `type` i `kunde.yaml` sier om det er for én kunde (`kunde`) eller har standardløsninger
(`standard`). Løypa fra en idé til en løsning står i pluginen `solution`; veien inn og ut av Neo, og repoet, i pluginen
`forvaltning`.

## Hvor hva står

Hver mappe har en README med formen, og hvilket steg i løypa som skriver der. Les den før du skriver i mappa.

| Hva | Hvor |
|---|---|
| Hvem som eier løsningene, godkjenneren, forvalteren, versjonene | `kunde.yaml` |
| Hvelvet, miljøene i Neo, maskinklienten, og oppsettet av hvert system | `.claude/neo.config.json` |
| Det som gjelder alle løsningene | [`felles/`](felles/README.md) |
| Målene, og prosessene som kan bli løsninger | [`felles/landskapet/`](felles/landskapet/README.md) |
| Løsningene | [`losninger/`](losninger/README.md) |
| Systemene Neo kobles til, og det kunden selv gjør | [`integrasjoner/`](integrasjoner/README.md) |
| Testene på tvers, og testbrukerne | [`test/`](test/README.md) |
| Konfigen i Neos format | [`oppsett/`](oppsett/README.md) |
| Det som kjører i Neo per miljø, og planene | [`snapshots/`](snapshots/README.md), [`reports/`](reports/README.md) |

## Reglene

- **Det som ikke har en form her, finnes ikke.** Ingen andre mapper eller filer enn dem README-ene beskriver; sjekken
  stopper dem.
- **Fra repoet endres Neo bare gjennom pluginen `forvaltning`, og bare sandkassen.** Sandkassen er kundens testrigg:
  under løkka (bygg, gjennomfør, test, før funnene, rett) gjennomføres en committet konfigversjon fra greina, og runden
  viser til den. `main` er det som gjelder: greina merges når runden er ren og sjekken er grønn, og `main`
  gjennomføres etter merge. Agenten merger selv. Står det en godkjenner i `kunde.yaml`, godkjenner hen endringene i
  `oppsett/`, med planen, før merge: godkjenningen er en godkjennende review på PR-en fra `godkjenner.github`. Krever
  GitHub en godkjenning, ber agenten om den. Kundens org-admin promoterer til produksjonen i Neo, og bare fra `main`.
- **Agenten gjør stegene i sandkassen selv,** med maskinklienten eller brukerens innlogging i UI: slår en flyt av og på,
  publiserer en veiviser, lager det Neo ikke skriver som fil ennå, og tar snapshot etterpå. Integrasjonene settes opp
  med `/forvaltning:integrasjoner`: tilgangen først, stegene i kundens systemer med identiteten i personaen, og hvert
  steg verifisert før det neste. Integrasjonene er per miljø i Neo: i `hos-kunden.md` står statusen og beviset per
  miljø, `hvem` er rollen hos kunden, og `gjor` sier om agenten eller et menneske gjør steget. Hva et menneske gjør, og hvordan et steg verifiseres, står i README-en til pluginen `solution`, under
  «Løkka».
- **Det som endres i Neo, er like gyldig.** Oppsettet kan endres både i Neo og i filene; ta snapshot før hver plan, og
  ta det som er endret i Neo, inn i `oppsett/` i samme PR. Planen sender alle filene og ville ellers satt det tilbake.
- **Generert er generert:** `snapshots/` og `reports/` skrives av `forvaltning`, ikke for hånd.
- **Ingen hemmeligheter i repoet.** Snapshot, plan og gjennomføring går med en maskinklient i sandkassen. Nøklene
  ligger bare i kundens hvelv, med faste navn, og skriptene henter dem for kjøringen. Hent eller legg aldri inn en
  verdi selv; hvordan et menneske gjør det, står i `/forvaltning:nokler`. Viser et system en hemmelighet, gjelder
  regelen i `docs/hvelvet.md` i pluginen `forvaltning`, under «Når et system viser en hemmelighet».
- **Kundespesifikt er kundens:** klienter, sertifikater, kontoer og delegeringer lages i kundens navn.
- **Feilsøk med systemenes egne svar:** når noe stopper mellom Neo og et eksternt system, sammenlign det Neo gjorde
  (`/monitoring:troubleshoot-run`) med det systemet selv sier (`/<system>:api`). Bare lesing.
- **Hvorfor en endring ble gjort, står i PR-en.** Det som er avgjort og varer, står der det gjelder.
- **Lever ikke før sjekken er grønn** (`check` i `.claude/method.json`).
