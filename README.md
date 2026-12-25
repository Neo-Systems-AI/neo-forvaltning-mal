# neo-forvaltning-mal

Malen for et repo med oppsettet i [Neo](https://neosystems.ai) som filer: løsningene, det som er felles for org-en,
og integrasjonene, med kildene og kravene de bygger på. Endringene går gjennom en PR med sjekken grønn, og dere
avgjør selv om noen skal godkjenne dem før merge. `type` i `kunde.yaml` sier hva slags repo det er:

- **`kunde`:** oppsettet for én kommune eller virksomhet.
- **`standard`:** standardløsninger som en partner eller Neo eier, og som kundene tar i bruk.

## Kom i gang

1. **Installer [Claude Code](https://docs.claude.com/en/docs/claude-code/setup)**, start det med `claude`, og
   **installer pluginene** fra markedsplassen på github.com:

   ```
   /plugin marketplace add Neo-Systems-AI/neo-forvaltning
   /plugin install forvaltning@neo-forvaltning
   ```

2. **Kjør `/forvaltning:start`.** Resten går derfra. Start fortsetter der du slapp, og viser trappa: verktøyene,
   innloggingene, repoet og pluginene, maskinklienten og nøklene, MCP-koblingen, kildene og systemene. Den lager
   repoet fra malen, eller kobler deg til repoet som finnes, intervjuer deg om deg selv, kommunen, målet og rammene,
   og skriver `kunde.yaml`, `.claude/neo.config.json` og kildene. Det du må gjøre selv (innlogginger, nøklene og
   maskinklienten i Neo), gir den deg ferdig forberedt, med kommandoen, lenken, verdiene og sjekken. Den ender med et
   snapshot av sandkassen forklart på vanlig norsk, og valget av hva som skal researches først.

**Repoet ligger hos den som eier oppsettet:** i kundens egen GitHub-organisasjon, på github.com eller på kundens
GitHub Enterprise. Har ikke kunden en organisasjon ennå, ligger repoet hos forvalteren med tilgang for kunden, og
flyttes når organisasjonen finnes.

**Nøklene** ligger bare i hvelvet, med faste navn pluginene bestemmer. Hvordan du legger dem inn, står i
`/forvaltning:nokler`. Skriptene henter dem for kjøringen med din egen `az login`, og ingen kopi lagres lokalt.

Løypa fra en idé til en løsning i bruk står i README-en til `solution`, og veien inn og ut av Neo i README-en til
`forvaltning`.

## Hvor hva står

Hele treet finnes fra start, og hver mappe har en README som sier hva som står der, formen, og hvilket steg i løypa
som skriver det. Les den før du skriver i mappa.

```text
kunde.yaml                    hvem som eier løsningene (type), godkjenneren, forvalteren og versjonene
felles/                       det som gjelder alle løsningene, med de samme leddene som en løsning
  kilder/                     det løsningene bygger på, ordrett med opphav eller koblet til (start og steg 01)
  forstaelse/                 roller, språket, partene og kanalene, systemene, porteføljen (start og steg 01)
  landskapet/                 målene, kandidatene per område og rekkefølgen (start og landskapet)
  krav/                       kravene flere løsninger deler (steg 03)
  design/                     valgene for flere løsninger eller hele org-en (steg 04)
losninger/                    én mappe per løsning: losning.yaml, kilder/, forstaelse/, krav/, design/, test/
integrasjoner/                systemene og utstederne av klientene: hos-kunden.md, og det systemet trenger fra Neo
test/                         testene som går gjennom flere løsninger
  personaer/                  testbrukerne, felles for alle løsningene
oppsett/                      konfigen i Neos format, én fil per objekt (steg 06)
snapshots/                    det som kjører i hvert miljø, skrevet av forvaltning
reports/                      planene fra Neo, skrevet av forvaltning
.claude/neo.config.json       hvelvet, miljøene i Neo, maskinklienten, og én del per system. Ingen hemmeligheter
```

Løypa fra en idé til en løsning i bruk (start, veivalget, landskapet og 01–10) står i README-en til pluginen
`solution`. Et kunderepo og et repo for
standardløsninger har samme struktur; forskjellen er hvem som eier løsningene. Konfigen i `oppsett/` er Neos eget
format: Neo skriver filene ved et snapshot, og vurderer dem i planen. Nøklene ligger i hvelvet; repoet sier bare
hvilket.

## Sjekken

`check` kjører på hver PR: sjekken av repoet fra pluginen `forvaltning`, hentet i en låst versjon og kontrollert mot
sha256, og gitleaks. Den ser at filene i `oppsett/` og `snapshots/` er Neos filer, ikke om innholdet er gyldig: det
avgjør Neo i planen. Rødt stopper; gult sier fra. Lokalt kjører pluginen den samme sjekken, og `check` i
`.claude/method.json` henter den låste versjonen. Versjonen byttes med en PR som endrer taggen (`sjekk-v<versjon>`) og
sha256 i `.github/workflows/check.yml` og `.claude/method.json`; `scripts/las-malen.mjs` i neo-forvaltning skriver begge.

## Godkjenningen

Fra repoet endres bare sandkassen, kundens testrigg. Under løkka gjennomføres en committet konfigversjon fra greina;
`main` er det som gjelder, og gjennomføres etter merge. Produksjonen får bare det som står på `main`, promotert av
kundens org-admin. Det som endres i Neo, er like gyldig, og tas inn i `oppsett/` med snapshotet før neste plan.

**I utgangspunktet merger agenten selv** når sjekken er grønn. Under oppsettet samler den verdiene i én PR. Hvor mye
styring dere vil ha i GitHub, avgjør dere, og agenten følger det dere har valgt:

| Dere vil | Dere setter | Da |
|---|---|---|
| At en person godkjenner endringene i løsningene | `godkjenner` i `kunde.yaml`, med navnet og brukernavnet i GitHub | ber agenten godkjenneren om en godkjennende review på PR-er som endrer `oppsett/`, med planen, og merger når den er gitt. Oppsettet av repoet og integrasjonene merger den fortsatt selv |
| At GitHub håndhever det | Regler for `main` (Settings → Rules → Rulesets) som krever PR, at `check` er grønn, og en godkjenning; eventuelt en `CODEOWNERS` | ber agenten om godkjenningen på hver PR reglene gjelder, og merger når den er gitt |

Uten noen av delene er `check` det som stopper en endring. En tom `godkjenner` er et gyldig valg, og ingen spør dere
om å fylle den ut.

## Versjonen

`VERSION` er malens versjon, og `verktoy` i `kunde.yaml` sier hvilken versjon av malen og `forvaltning` repoet er
laget for.

Starten av økta sier fra når repoet er på en eldre mal enn pluginen er laget for. `/forvaltning:oppdater` tar inn
endringene i malen fra repoets versjon til den nyeste, fil for fil: det dere ikke har endret, byttes, det dere har
endret, slås sammen, og en konflikt avgjør dere. Den låste sjekken og `verktoy` følger med, og alt blir én PR.

## Lisens

MIT, se [`LICENSE`](./LICENSE).
