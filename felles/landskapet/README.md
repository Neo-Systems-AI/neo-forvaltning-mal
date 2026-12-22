# Landskapet

Landskapet er prosessene som kan bli løsninger, vurdert så valget av den neste kan begrunnes: målene, og kandidatene
per område med det som avgjør om og når de bygges. Det står bare her, i `felles/`, og holdes ved like for hele
repoet. Et landskap som gjelder mange kommuner, står i et repo for standardløsninger.

| Fila | Hva den svarer på | Hvem skriver |
|---|---|---|
| `malene.md` | Hva som gjør vondt, og hva som er godt nok | Start, fra intervjuet |
| `malene.md`, under «Rekkefølgen» | Rekkefølgen kandidatene tas i, med en begrunnelse | Landskapet (`solution:research-landscape`) |
| `<omrade>.md` | Kandidatene i ett område (byggesak, oppvekst, helse og omsorg …) | Landskapet |

~~~markdown
<!-- felles/landskapet/malene.md -->
# Målene

- Byggesakene uten ansvarsrett venter for lenge på svar. [E1]
- Godt nok er svar innen fristen i saker som er komplette. [E1]

## Rekkefølgen

1. `pipefornyelse`: størst volum, og kontrollen er regelstyrt. Svarer på det første målet.

## Det kildene ikke svarer på

- Hvor mange saker blir liggende over fristen i dag?
~~~

~~~markdown
<!-- felles/landskapet/byggesak.md -->
# Byggesak

## Overlappet

- Pipefornyelse og tilbygg uten ansvarsrett har den samme kontrollen av at søknaden er komplett. [K3 § 20-4]

## Sakstypene

| Familie | Kandidatene |
|---|---|
| Byggesak uten ansvarsrett | `pipefornyelse` |

## pipefornyelse Pipefornyelse

```yaml
blir: sakstypen pipefornyelse, i familien byggesak uten ansvarsrett
losning: pipefornyelse        # når kandidaten er valgt og løsningen er laget
```

- **Hjemmelen:** tiltaket kan søkes uten ansvarsrett. [K3 § 20-4]
- **Volumet:** omtrent 120 søknader i året i postjournalen. [K5]
- **Det som kan automatiseres:** kontrollen av at søknaden er komplett, fordi vilkårene er faste og står i
  søknaden. [K3, E1]

### Hullene

- Hvor mange søknader mangler vedlegg i dag?
~~~

- **En områdefil** har en valgfri innledning før kandidatene, med «Overlappet» (det prosessene deler) og
  «Sakstypene» (hvordan kandidatene grupperes), og så kandidatene. Tabeller er lov. En annen `##`-overskrift er rød.
- **En kandidat er et item:** `## <id> <tittel>`, med en yaml-blokk rett under. Id-en er den samme i rekkefølgen.
  `blir` sier hvilken sakstype eller familie den blir, og kandidatene med samme familie er grupperingen. `losning`
  settes når kandidaten er valgt, og viser til mappa i `losninger/`.
- **En prosess med varianter** blir én kandidat per variant som kan bli sin egen sak eller variant i Neo, og familien
  i `blir` samler dem.
- **Feltene står som påstander:** hjemmelen og kilden, volumet, og det som kan automatiseres og hvorfor. Hver påstand
  viser til en kilde i registeret i [`felles/kilder/`](../kilder/README.md), som i forståelsen. Intervjuet er en kilde.
- **Hullene** står under overskriften «Hullene» i kandidaten, og «Det kildene ikke svarer på» i `malene.md`. De er
  ikke påstander.
- **Prioriteringen og gevinsten:** rekkefølgen er en begrunnelse, ikke en modell. Volumet og det som kan automatiseres
  føres som tekst med kilde. En modell for gevinst og prioritering (poeng, kost, nytte) lages når en reell sak
  trenger den.
- **Når en kandidat velges,** blir den en løsning i `losninger/`, og researchen på prosessen bygger på vurderingen
  her.

Sjekken stopper en påstand uten kilde, en kilde som ikke står i registeret i `felles/kilder/` eller er trukket
tilbake, en kandidat uten `blir`, en `losning` som ikke finnes, en id som står to steder, en id i rekkefølgen som ikke
er en kandidat, en `##`-overskrift som verken er en kandidat eller en del av innledningen, en innledning etter
kandidatene, og en fil eller mappe som ikke har formen over. Om vurderingen er god, avgjør ingen sjekk: det gjør
kontrollen mot kildene, av en agent som ikke skrev landskapet.
