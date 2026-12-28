# Personaene

En persona er en testbruker eller en som setter opp systemene: en person med rolle og team i Neo, og identitetene den
trenger i systemene rundt. Samme persona brukes i alle løsningene og i oppsettet av integrasjonene, én fil per persona.
Agenten leser identiteten her før den logger inn, og spør ikke personen om det som står her.

```yaml
# test/personaer/saksbehandler.yaml: testcasene skriver «persona: saksbehandler»
navn: Sara Saksbehandler
rolle: saksbehandler                 # jobbrollen i Neo
team: [parkering]
identiteter:
  neo: { epost: sara@test.example }
  idporten: { miljo: test, innlogging: testid, fnr: "<syntetisk person fra Tenor>" }
  altinn: { miljo: tt02, innlogging: testid, fnr: "<syntetisk person fra Tenor>" }
```

```yaml
# test/personaer/oppsett.yaml: den som setter opp integrasjonene
navn: Den som setter opp integrasjonene
rolle: administrator
team: []
identiteter:
  neo: { epost: "<brukerens egen innlogging i sandkassen>" }
  samarbeidsportalen: { miljo: test, innlogging: testid, fnr: "<syntetisk daglig leder fra Tenor>", handler-for: "<testorganisasjonen>", rettighet: Selvbetjening av klienter i ID-porten/Maskinporten }
  fiks-forvaltning: { miljo: test, innlogging: testid, fnr: "<syntetisk daglig leder fra Tenor>", handler-for: "<testorganisasjonen>", rettighet: administrator for organisasjonen }
  ansattporten: { miljo: produksjon, innlogging: egen, handler-for: "<kundens organisasjonsnummer>", rettighet: Selvbetjening av klienter i ID-porten/Maskinporten }
```

## Identitetene

Én nøkkel per system: `neo`, `idporten`, `altinn`, `ansattporten`, `samarbeidsportalen`, `fiks-forvaltning`,
`altinn-studio`, `entra`, `documaster` eller `tenor`. Hver identitet sier det som trengs for å logge inn:

| Feltet | Hva |
|---|---|
| `miljo` | Miljøet i systemet: `test`, `tt02` eller `produksjon` |
| `innlogging` | `testid`: en syntetisk person med TestID i et testmiljø; agenten klikker seg fram til feltet, og personen limer inn fødselsnummeret agenten gir i samtalen. `egen`: en ekte identitet; personen logger alltid inn selv |
| `fnr` | Fødselsnummeret til den syntetiske personen, bare med `testid` |
| `handler-for` | Organisasjonsnummeret identiteten handler for. Agenten velger den virksomheten etter innloggingen |
| `rettighet` | Rollen eller rettigheten identiteten må ha i systemet |
| `epost` | Brukernavnet i Neo eller Entra |

- **Bare testidentiteter står med fødselsnummer:** syntetiske personer fra Tenor (måneden er lagt til 80) og
  testorganisasjoner. Aldri en ekte person. Måneden lagt til 40 er et H-nummer, og det er en ekte person.
- **En ekte identitet** (`innlogging: egen`) er personens egen innlogging, for eksempel i produksjon. Den står uten
  fødselsnummer: bare systemet, miljøet, organisasjonen og rettigheten.
- **Ingen passord eller nøkler.** TestID har ikke passord. Agenten skriver aldri et fødselsnummer, et passord eller en
  engangskode inn i en innlogging, så en testbruker som logger inn med passord, for eksempel MinID i test, føres som
  `egen`: personen logger inn.
- **Identiteten for et system er kundens å oppgi.** Mangler en persona med identiteten for et system stegene gjøres i,
  sier oversikten over integrasjonene det før steget starter.
- **Hvem som logger inn, følger `innlogging`,** ikke systemet. Regelen står ett sted: «Innloggingen i et system» i
  `docs/oppsettet.md` i pluginen `forvaltning`.
- **Personaen velges ut fra organisasjonen.** En klient hører til en organisasjon (`organisasjon` på klienten i
  `.claude/neo.config.json`, ellers kundens), og agenten logger inn som personaen som handler for den. Har klientene
  hver sin organisasjon, har hver organisasjon sin persona.
- **Personaen er et medlem i organisasjonen, valgt inn i sandkassen.** En sandkasse som er koblet til organisasjonen,
  har ingen egne medlemmer: de speiles fra organisasjonen, med de samme rollene. Personaen må derfor finnes som medlem
  i organisasjonen med rollen i `rolle`, og velges inn i sandkassen av en administrator i organisasjonen, innlogget i
  Neo. Det er et menneskesteg: agenten gjør det ikke med maskinklienten. Før en testrunde ser agenten i medlemslista
  i sandkassen, med brukerens innlogging, at personaen står der med rollen.
- **Teamet** setter agenten opp i sandkassen etter brukerens ja. Det er miljø, ikke konfig.

Sjekken stopper en persona uten `navn` eller `rolle`, en persona med `hemmeligheter` eller en hemmelighet med verdi, et
fødselsnummer som ikke er syntetisk, et fødselsnummer på en egen innlogging, en annen `innlogging` enn `testid` og
`egen`, og et `handler-for` som ikke er et gyldig organisasjonsnummer. Et system den ikke kjenner, er gult.
