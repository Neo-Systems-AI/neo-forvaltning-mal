# Kildene

Kildene er kunnskapsgrunnlaget løsningene bygger på: i `felles/kilder/` det som gjelder alle løsningene (kunden, eller
målgruppen og feltet i et repo for standardløsninger), og i `losninger/<losning>/kilder/` det som gjelder én løsning.
Start registrerer intervjuet og koblingene, og steg 01, landskapet og steg 02 i løypa (`solution`) skriver resten.
Formen er den samme begge steder.

```markdown
<!-- losninger/parkering/kilder/kilder.md -->
| Id | Hva | Eier | Leses med | Dato på dokumentet | Dato lest | Lenke | Lagret |
|---|---|---|---|---|---|---|---|
| K1 | Forskrift om parkering for forflytningshemmede | Samferdselsdepartementet | fil | 2023-01-01 | 2026-11-26 | https://lovdata.no/… | [`filer/K1_forskriften.md`](filer/K1_forskriften.md) |
| K2 | Rutinene for parkeringstillatelser, på intranettet | Seksjon for parkering | connector Microsoft 365 | | 2026-11-26 | https://… | |
| E1 | Intervjuet ved start | Forvalteren | fil | 2026-11-20 | 2026-11-20 | | [`filer/E1_intervju.md`](filer/E1_intervju.md) |
```

- **Registeret er `kilder/kilder.md`:** én rad per kilde, med id-en i første kolonne. `K<n>` er et dokument, `E<n>` en
  e-post, en samtale eller et møte. Id-ene gjelder der registeret står: `K1` i en løsning er en annen kilde enn `K1` i
  `felles/`.
- **Eier** er den som eier kilden: utgiveren av et dokument, eller den som holder en kilde som lever et annet sted.
- **Leses med** sier hvordan Claude leser kilden: `fil` (lagret i `kilder/filer/`), `connector <navn>` (en connector
  i Claude, som Microsoft 365 eller Google Drive), eller `mcp <server>` (en MCP-server i `.mcp.json`). En kilde som
  leses med en connector eller en MCP-server, kan stå uten fil. Om den leses løpende eller tas inn som et
  øyeblikksbilde, avgjøres når den registreres.
- **Fila lagres i `kilder/filer/`,** med id-en først i navnet, og raden viser til den med stien under `kilder/`
  (`filer/K1_forskriften.md`). Tekst fra en nettside lagres ordrett som markdown, med lenken og datoen øverst. Fra en
  kilde som bor et annet sted, lagres innholdet bare når det trengs som bevis, med opphavet.
- **Et møte eller en samtale lagres som det ble sagt:** transkripsjonen, med organisasjonen eller rollen til den som
  snakker. Et sammendrag av møtet er ikke en kilde.
- **Et intervju er en samtale (`E<n>`),** også intervjuet med Claude ved start: spørsmålene og svarene slik de ble
  skrevet. Det personen sa, står som påstander i forståelsen og landskapet med intervjuet som kilde.
- **En kilde endres og slettes aldri.** En ny versjon får en ny id og en ny fil. Skal en kilde ut (den skulle ikke vært
  lagret), trekkes den tilbake med `Trukket tilbake: <grunnen>` i raden, og da kan fila tas bort.
- **Det som ikke er kundens, lagres ikke:** personopplysninger, og hemmeligheter. Ta et utdrag uten dem.

Sjekken stopper en fil i `kilder/filer/` som er endret på endringen, en som er slettet uten å være trukket tilbake, en
fil som ikke står i registeret, og en kilde som er trukket tilbake uten grunn.
