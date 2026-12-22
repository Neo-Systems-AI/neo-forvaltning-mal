# Testene

Testene prøver oppsettet i Neo, skrevet i steg 05 og kjørt i steg 09, slik en saksbehandler møter det, med syntetiske saker. Ingen ekte personer.

| Hva | Hvor |
|---|---|
| Testcasene for én løsning, én fil per sak | `losninger/<losning>/test/testcaser/<navn>.yaml` |
| Testplanen, og det et menneske lager i sandkassen før runden | `losninger/<losning>/test/testplan.md` |
| Rundene, funnene og overleveringen for en endring | `losninger/<losning>/push/<navn>/` ([push-mappa](#push-mappa)) |
| Testene som går gjennom flere løsninger | `test/<navn>.yaml` |
| Testbrukerne, felles for alle løsningene | `test/personaer/<navn>.yaml` ([personaene](personaer/README.md)) |

```yaml
# losninger/parkering/test/testcaser/etter-fristen.yaml
beskrivelse: En søknad som kommer inn etter fristen, og avvises
persona: saksbehandler        # test/personaer/saksbehandler.yaml
inn:                          # saken slik kanalen leverer den
  mottatt: 2027-03-02
forventet:
  krav: [eksempel-svarfrist]      # kravene testcasen prøver
  utfall: avvist
```

- **`forventet`** sier hva oppsettet skal gjøre med saken, og `forventet.krav` hvilke krav den prøver. Kravene finnes
  i en `krav/`.
- **`persona`** er navnet på fila i `test/personaer/`, uten `.yaml`. En persona som ikke finnes, er gul.
- **`inn`** har formen til kanalen saken kommer fra.
- **`data`** er navnet på datacasen i `losninger/<losning>/data/caser/`, uten `.yaml`, når løsningen har testdata
  ([testdataene](../felles/data/README.md)). Testcasen kopierer ikke personene eller fasiten.
- **En test i `test/`** har i tillegg `losninger:`, med minst to løsninger den går gjennom.
- **En runde som er kjørt, endres ikke.** Neste runde er en ny seksjon i `resultater.md` i push-mappa, med konfigversjonen øverst.
- **Testplanen har et punkt per krav:** en overskrift med en yaml-blokk rett under som sier kravene punktet prøver.
  Riggen og resten av planen står som vanlig tekst.

````markdown
<!-- losninger/parkering/test/testplan.md -->
## p1 Søknaden kommer inn etter fristen

```yaml
krav: [eksempel-svarfrist]
```

Saksbehandleren ser at fristen er passert, og avslaget foreslås.
````

- **Passord og nøkler** står aldri i en testcase eller en persona.

## Push-mappa

En endring av en løsning med ett formål er et push: den første versjonen, en ny regel, eller det en ny versjon av Neo
krever. Alt pushet har etter at testplanen er skrevet, står i `losninger/<losning>/push/<navn>/`: hver runde i
sandkassen, hver fiksrunde og hvert funn, til pushet er ferdig. Navnet har små bokstaver, tall og bindestrek
(`forste-versjon`). En runde eller en fiksrunde får aldri en egen mappe eller en egen fil. Kravene, testplanen og
datakartet står i løsningen og beskriver den slik den er nå; push-mappa er det som skjedde på veien dit.

Sandkassen er kundens testrigg. Det som prøves der, er en konfigversjon: commiten som ble gjennomført, fra greina
under løkka eller fra `main` etter merge.

| Fila | Hva den er | Hvordan den skrives |
|---|---|---|
| `resultater.md` | Det som skjedde i hver runde, én seksjon per runde. Øverst i seksjonen: konfigversjonen (sha-en og greina), miljøet, versjonen av Neo, hvem som var med og tidsvinduet. Så resultatet per punkt i testplanen med beviset, det som ikke ble prøvd med grunnen, og innsatsen per steg | Den eneste loggen: en ny seksjon legges til, og en seksjon endres aldri etterpå |
| `funnliste.md` | Alt som krever handling: én rad per funn med id-en, kilden (agenten, personen, Neo), steget, beviset, statusen og hjemmet (konfigen, testen, et ønske til Neo, metoden) | Én rad per funn, til det er løst eller avvist. Nytt belegg legges i raden som finnes |
| `overlevering.md` | Neste steg øverst, med forutsetningene for det, hvor pushet står, og hvordan arbeidet tas opp igjen | Skrives om hver gang. Ingen historikk |
| `bevis/` | Skjermbilder, opptak og logger fra rundene: png, jpg, gif, webp, json og txt | Navngitt med runden og punktet (`r2-i5.png`) |

Ingen andre filer eller mapper. Bevisene har bare syntetiske testdata.

Sjekken stopper en testcase uten `beskrivelse` eller `forventet.krav`, et krav som ikke finnes, noe annet i `test/` i
en løsning enn `testcaser/` og `testplan.md` (også den gamle `runder/`), noe annet i en push-mappe enn det faste
settet, et krav i løsningen uten et punkt i testplanen når testplanen finnes, og en `data` som ikke peker til en
datacase i løsningen.
