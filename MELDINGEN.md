# Meldingen in Muis (v4.22)

Muse zet een melding klaar door `meldingen.json` in deze
map aan te passen en met één GitHub-commit te pushen naar
`sokkenboer/zwevende-muse` (branch `main`). Muis haalt het
bestand cache-busted op: elke 5 minuten, bij scherm
aan/ontgrendelen, bij service-start en via de wekker.
Ophalen + stille melding mag tijdens gesprek;
wakker/trillen/zelf openen
alleen als het scherm aan en ontgrendeld is, stil heropenen na
30 minuten tot gelezen (tril max 1 keer, geen pling), nachtelijk (23:00-07:00) stil
behalve type `medicijnen`.

## Formaat

```json
{"meldingen": [
  {"id": "uniek-id-zonder-spaties",
   "type": "video",
   "titel": "Video klaar",
   "tekst": "Je video staat klaar in Muse.",
   "uitleg": "Open Muse om hem te bekijken.",
   "vanafMs": 0,
   "totMs": 0}
]}
```

- `type`: `video`, `update`, `ochtend`, `medicijnen` of
  `algemeen`.
- `id`: uniek per melding; gelezen ids onthoudt Muis op
  het toestel, dus dezelfde id komt nooit terug.
- `vanafMs`/`totMs`: epoch-milliseconden. `0` = meteen /
  7 dagen geldig. Voor ochtendoverzicht/medicijnen zet
  `vanafMs` op het gewenste moment.
- Meerdere meldingen mogen tegelijk in de lijst; Muis
  toont de eerste op de balk met `(+n)` erbij.

## Privacy-grens (hard)

Dit bestand is publiek leesbaar op GitHub. Alleen
generieke, niet-gevoelige tekst: nooit codes, sleutels,
deelcode, adressen, telefoonnummers of prive-details.
Gevoelige inhoud hoort in de Muse-app zelf; de melding
in Muis is alleen het seintje ("er staat iets klaar").

## Toestemming vragen (v4.23)

Een melding kan toestemming vragen met
`"toestemming": true` (of `"vraag": "toestemming"`,
of `"type": "toestemming"`). Muis toont dan onder de
meldingenbalk blauwe **Toestaan** / **Weigeren**
knoppen. Het antwoord onthoudt Muis alleen lokaal op
het toestel; het komt nooit terug in dit publieke
bestand. Tik op de balk toont alleen de uitleg; de
melding verdwijnt pas na Toestaan of Weigeren.

Eerlijke grens: Muse-/GitHub-goedkeuringen in de
Muse-app kan Muis niet overnemen. Eigen Android-
toestemmingen van Muis (microfoon, contacten, direct
bellen, meldingen, zweven, updates installeren)
staan in Muis zelf met dezelfde knoppen.
