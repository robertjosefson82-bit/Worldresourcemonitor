# Worldresourcemonitor

Följer världshändelser och visar vilka råvaror, grödor, metaller, fraktrater och sektorer som väntas påverkas. En regelbaserad beroendekarta sprider varje händelse led för led, till exempel Hormuzsundet → LNG → ammoniak → urea.

## Filer

| Fil | Innehåll |
|---|---|
| `index.html` | Hela appen: beroendekartan (noder `N`, regler `E`), sektorkopplingar och gränssnitt |
| `events.json` | Händelserna. Uppdateras varje morgon av en schemalagd Claude-uppgift |
| `weights.json` | Gemensamma ändringar av regelvikter, t.ex. `{"hormuz__urea": 0.7}` |

## Händelseformat

```json
{
  "id": "2026-12-03-el-nino",
  "title": "Rekordstark El Niño väntas hålla i sig in i 2027",
  "date": "2026-12-03",
  "type": "Väder eller klimat",
  "direction": 1,
  "severity": 3,
  "summary": "Kort beskrivning.",
  "source": "https://…",
  "sourceName": "wmo.int",
  "triggers": ["elnino"],
  "status": "aktiv",
  "origin": "auto"
}
```

- `direction`: `1` störning (priser upp), `-1` lättnad
- `severity`: `1` låg, `2` medel, `3` hög
- `triggers`: nod-id:n ur listan `N` i `index.html`
- `status`: `aktiv` eller `avslutad`

Händelser och vikter som läggs in på sidan sparas bara i den egna webbläsaren. För att visa dem för alla kopieras de som JSON och läggs in i filerna ovan.

Modellen är en förenkling och ger varken prisprognoser eller investeringsråd.
