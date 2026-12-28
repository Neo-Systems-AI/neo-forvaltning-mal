# Kravene

Kravene er det som må holde, skrevet i steg 03 i løypa: ett per vilkår, regel, steg, dokument eller rolle. De står i `krav/` i løsningen, i en
fil per dimensjon med samme navn som i forståelsen (`krav/forlop.md`), og det som er felles for flere løsninger, i
`felles/krav/`. Et krav sier hva som må holde; designet og oppsettet sier hvordan.

Et krav er et item: `## <id> <tittel>`, en yaml-blokk rett under, og forklaringen som tekst. Eksempelet under er
oppdiktet, for å vise formen. Det er ikke et krav i dette repoet, og navnene peker ikke på noe som finnes.

````markdown
## eksempel-svarfrist Eksempel: søknaden får svar innen fristen

```yaml
flyt: deterministisk
hvorfor: Eksempel. Forskriften gir søkeren svar innen en frist etter mottak.
kilde: [K1, forstaelse/forlop.md#forløpet]
blir:
  - fil: oppsett/case-types/eksempel.yaml
  - steg: Teamet «Eksempel» settes opp i Neo
    hvorfor: Team er miljø, ikke konfig
    miljo:
      sandkasse:
        status: ferdig         # ikke-startet, i-gang, ferdig eller gjelder-ikke
        bevis:
          dato: 2027-01-12
          hvordan: ui          # api, ui, bruker eller kan-ikke
          hva: "Teamet «Eksempel» står under Team i sandkassen, med rollen saksbehandler"
  - onske: Fristen vises i oversikten over sakene
    hvorfor: Neo viser ikke fristen der ennå
```

Det som trengs for å forstå kravet, og det som er uavklart.
````

- **Id-en** er kort, med små bokstaver og bindestrek, og brukes bare én gang i repoet. Testene viser til den.
- **`flyt`** sier hvem som utfører kravet: `deterministisk` (en fast regel på dataene), `agentisk` (en agent leser og
  foreslår, og et menneske godkjenner) eller `menneske` (skjønn eller en beslutning).
- **`hvorfor`** er én setning, med hjemmelen eller grunnen.
- **`kilde`** er id-er i registeret på samme sted, eller stier til forståelsen, relative til løsningen (eller
  `felles/`), med anker: `forstaelse/forlop.md#forløpet`. Det som er felles, nås fra en løsning med
  `../../felles/forstaelse/roller-og-tilgang.md`.
- **`blir`** er hva kravet ble, én linje per ting: `fil` (en konfigfil i `oppsett/`, fra roten:
  `oppsett/<mappa for typen>/<navn>.yaml`), `steg` (noe som gjøres i Neo utenfor filene, også det Neo ikke skriver som fil ennå, som står i `ikke-med.md` i snapshotet)
  eller `onske` (noe Neo ikke har ennå). `steg` og `onske` har `hvorfor`. Det finnes ingen egen sporingsfil.
- **Et steg har statusen og beviset per miljø i Neo** (`miljo` på steget), i samme form som stegene i
  `integrasjoner/<system>/hos-kunden.md`: `status`, og `bevis` med `dato`, `hvordan` og `hva` når steget er verifisert.
  Et steg miljøet ikke trenger, har `status: gjelder-ikke` med `hvorfor`. Et steg uten bevis er ikke ferdig: `klar.mjs`
  i pluginen `forvaltning` viser det som mangler til beviset er ført. Står det samme steget på flere krav, føres
  statusen og beviset ett sted.
- **`dekker` i beviset** er nøklene `klar.mjs` viser for det maskinklienten ikke kan lese i Neo: en veiviser som er
  publisert (`veiviser:<sakstypen>`), en kartkilde organisasjonen har sin egen kopi av (`kartkilde:<nøkkelen>`), en
  evne på en integrasjon. Agenten leser det i Neo-UI, og fører nøkkelen: `dekker: ["veiviser:eksempel"]`. Et bevis for
  en veiviser gjelder til fila endres.
- **`blir` kan stå tomt** mens løsningen er i `utkast`. Når den er `i-test` eller `i-bruk`, er et krav uten `blir`
  rødt. I `felles/krav/` er det gult.
- **Et krav fra hjemmelen tas aldri bort.** Det kan oppfylles på en annen måte.

Sjekken stopper en overskrift i `krav/` uten yaml-blokken rett under, et krav uten `flyt`, `hvorfor` eller en kilde som
finnes, en id som er brukt før, en `blir.fil` som ikke finnes eller ikke er en konfigfil i `oppsett/`, og et
`blir.steg` med et miljø Neo ikke har, en ukjent status, eller et bevis uten `dato`, gyldig `hvordan` eller `hva`.
