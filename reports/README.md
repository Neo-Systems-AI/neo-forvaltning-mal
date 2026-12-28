# Planene

Planene fra Neo, skrevet av `/forvaltning:plan`: `plan-<miljø>.md` (i klartekst, til PR-en) og `plan-<miljø>.json` (det
gjennomføringen sjekker mot). Neo prøver alle filene i `oppsett/` samlet i sandkassen uten å lagre, og sier per fil hva
den vil gjøre: opprette, endre, la stå, eller avvise med grunnen.

Planen committes, og står i PR-en. Krever GitHub en godkjenning, er godkjenningen av PR-en godkjenningen av akkurat
denne planen. Gjennomføringen (`/forvaltning:gjennomfor`) lager planen på nytt, og stopper hvis den ikke er den som er
committet. Under løkka kjører den fra greina, som en konfigversjon i sandkassen; etter merge fra `main`. Ikke skriv her
for hånd.
