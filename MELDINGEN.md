# Meldingen in Muis (v4.22)

Muse zet een melding klaar door `meldingen.json` in deze
map aan te passen en met één GitHub-commit te pushen naar
`sokkenboer/zwevende-muse` (branch `main`). Muis haalt het
bestand cache-busted op (v4.44): direct bij openen
van muisje, scherm aan/ontgrendelen, service-start
en instellingen openen, daarna elke minuut en via
de wekker. Analyse/github/toestemming/medicijnen
staan altijd vooraan op de balk bovenin.
Ophalen + stille melding mag tijdens gesprek;
zelf vol in beeld openen (ook als muisje niet zweeft)
alleen als het scherm aan en ontgrendeld is, stil heropenen
tot gelezen, geen pling en geen tril, geen rood puntje,
balk in het tekstvenster aanklikbaar en volledig
leesbaar (hoogte groeit mee, tekst nooit afgesneden)
(Installeren/Gelezen/Toestaan/Weigeren), nachtelijk
(23:00-08:00) stil behalve type `medicijnen`.
Muisje stopt om 00:00 met zweven en gaat om 08:00
automatisch weer zweven, tenzij Robert haar eerder
wakker maakt. Bij update zegt ze rustig:
"Robert, er staat een update voor je klaar."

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

- `type`: `video`, `update`, `ochtend`, `medicijnen`,
  `analyse` of `algemeen`.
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
of `"type": "toestemming"`). Muis toont dan in het
tekstvenster onder de meldingenbalk blauwe **Toestaan** / **Weigeren**
knoppen. Het antwoord onthoudt Muis alleen lokaal op
het toestel; het komt nooit terug in dit publieke
bestand. Tik op de balk toont alleen de uitleg; de
melding verdwijnt pas na Toestaan of Weigeren.

Eerlijke grens: Muse-/GitHub-goedkeuringen in de
Muse-app kan Muis niet overnemen. Eigen Android-
toestemmingen van Muis (microfoon, contacten, direct
bellen, meldingen, zweven, updates installeren)
staan in Muis zelf met dezelfde knoppen.

## GitHub-seintje (v4.31)

Wacht er een Muse-/GitHub-goedkeuring (blauwe
Toestaan-knop in de Muse-app) voor een bouw/push,
dan zet Muse een seintje klaar:

```json
{"meldingen": [
  {"id": "github-goedkeuring-UNIEK",
   "type": "github",
   "titel": "GitHub goedkeuring wacht in Muse-app",
   "tekst": "Toestaan doe je in de Muse-app.",
   "uitleg": "Tik in de Muse-app op Toestaan. Muis kan die goedkeuring niet overnemen; dit is alleen het seintje.",
   "vanafMs": 0, "totMs": 0}]}
```

Ook `"vraag": "github"` (met type `toestemming`)
telt als GitHub-seintje. Muis toont de vaste balk
"GitHub goedkeuring wacht in Muse-app", geen rood
puntje, geen pling, geen tril, en de balk in het
tekstvenster blijft
staan tot Robert op Gelezen tikt. Er staan bewust
geen Toestaan/Weigeren-knoppen in Muis voor dit
type: goedkeuren kan alleen in de Muse-app.
Alleen generieke tekst, nooit codes/details.

## Ochtendregistratie (v4.35, vangnet v4.37)

Telefoon en tablet tellen samen: de eerste
ontgrendeling van de kalenderdag (na scherm uit/
vergrendeld) is de ochtendstart, geen vaste
starttijd, ook om 02:00. Vangnet v4.37: mist de
service het ontgrendel-seintje, dan registreert
de eerste keer dat muisje of de Muis-instellingen
die dag opent, de service start, of Robert
terugkeert in de instellingen alsnog -- alleen
met scherm aan en ontgrendeld en alleen als er
vandaag nog geen registratie staat. Muisje wordt op dat
toestel wakker en gaat zweven, geen pling/tril;
op het andere toestel geen dubbele ochtend.
Alleen datum + tijd + toestelsoort (telefoon/
tablet) wordt versleuteld onder de deelcode
gedeeld via het register, nooit in dit publieke
bestand. Nachtstilte 23:00-08:00 voor updates/
meldingen blijft, behalve medicijnen en behalve
dat eerste gebruik zelf muisje wakker maakt.

## Analyse-terugbericht (v4.43)

Zegt Robert "Analyseer" tegen muisje, dan deelt muisje
versleuteld chat, beeld, audiofragmenten, foutlog,
toestelstatus, netwerk en mic-niveau met Muse
(aan/uit per onderdeel in Muis-instellingen). Muse
leest dat met `node ~/workspace/muisje-wensen/ophalen.mjs
chat|beeld|audio|analyse` en zet het terugbericht als
melding met `"type": "analyse"` in dit bestand, bijv.
titel "Analyse klaar", tekst generiek, uitleg kort wat
er fout ging en wat de fix is. Alleen generieke tekst,
nooit codes of prive-details; details blijven in de
Muse-app. De balk blijft staan tot Gelezen.
