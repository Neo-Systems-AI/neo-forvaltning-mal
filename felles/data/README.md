# Testdataene

Dataene testene trenger, ved siden av konfigen: hvem sakene handler om, kundens verden, sakene slik de kommer inn, og
fasiten. Datasporet i løypa (`data-01` til `data-05` i `solution`) skriver dem, og sporene møtes i testene (steg 05).
Kundens verden og kildene står her i `felles/data/`, og datakartet, datacasene og dokumentene står i
`losninger/<losning>/data/`.

```text
felles/data/
  kilder.yaml          kildene dataene hentes fra
  verden/              kundens verden, delt mellom løsningene: skolene, kretsene, kapasiteten
losninger/<losning>/data/
  datakart.md          scenario × lag: slaget, kilden, dekningen og gapene
  caser/<case>.yaml    personene og fasiten for ett scenario
  dokumenter/          de syntetiske vedleggene
```

## Prinsippene

- **Hvert faktum står ett sted,** og testcasen peker til datacasen (`data: <case>`) i stedet for å kopiere den.
- **Hver verdi sier hvor den kom fra, når, og hvilket slag den er:** *fakta* (en kilde svarer), *avledning* (Neo
  regner den ut) eller *vurdering* (regnes aldri ut på forhånd; det scenarioet venter, står i testcasen).
- **Personene er syntetiske, fra et testmiljø** (Tenor), og ingenting lages som motsier det testmiljøet sier om dem.
  Et ekte fødselsnummer eller en ekte person i repoet er et brudd.
- **Det kunden har, men ingen åpen kilde gir,** lages syntetisk ut fra de ekte tallene, og merkes `syntetisk: true`.

## `kilder.yaml`

```yaml
kilder:
  - id: skolekretser
    hva: Barneskolekretsene, med kretsnummer og navn
    url: https://example.com/arcgis/rest/services/Skolekretser/FeatureServer/0
    protokoll: arcgis-rest      # arcgis-rest, wfs, ogc-api, rest, testmiljø, …
    tilgang: åpen               # åpen, eller nøkkelen i hvelvet (navnet, aldri verdien)
    sjekket: 2026-12-01         # sist et rått kall ga riktig svar på et kjent punkt
    mot: folkeregisteret        # den uavhengige kilden den er sjekket mot, når det finnes
```

## `datakart.md`

Først verden: tidspunktet testene spilles i (et skoleår, et regelverk i kraft), det som har endret seg hos kunden
siden scenarioene ble skrevet, og hvordan et scenario er oversatt til verden nå. Så én tabell for det som gjelder alle
scenarioene.

Deretter én seksjon per scenario: delen av forløpet det prøver (søknaden, innhentingen, vedtaket, klagen) og utfallet
kunden venter, og en tabell med laget (personene, kundens verden, saken, dokumentene, systemene vi ikke når), verdien,
slaget, kilden (id-en i `kilder.yaml`) og dekningen: `ekte`, `testmiljø`, `syntetisk`, `mock` eller `hull`.

Til sist hullene, hvert med det det stopper og hva som kan lukke det.

## `caser/<case>.yaml`

```yaml
# losninger/skolebytte/data/caser/naermeste-skole.yaml
beskrivelse: Barnet bor i kretsen og søker nærmeste skole
personer:
  - rolle: barn
    fnr: "01011012345"          # fra testmiljøet
    fakta: { adresse: Eksempelveien 1, foreldreansvar: felles }
    lest: 2026-12-01            # datoen faktaene ble lest; klargjøringen leser dem på nytt
  - rolle: forelder
    fnr: "02028012345"
fasit:
  krets: { verdi: "1", slag: fakta, kilde: skolekretser }
  avstand_m: { verdi: 850, slag: avledning, kilde: neo, referanse: 870 }
```

Sjekken stopper en datacase uten `beskrivelse`, uten `personer`, eller med en person uten `rolle` eller `fnr`, en
testcase som peker til en datacase som ikke finnes, og andre filer og mapper i `data/` enn dem over. Fakta uten
`lest` er gult. Passord og nøkler står aldri i en datacase.
