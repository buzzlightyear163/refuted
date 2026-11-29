Kategori: Labb (testar regler live) · närmast Köpmotorer
Tagline: Most edges die here.
Plattform: Raydium LaunchLab (labbet testar pump.fun-launches)
CA: 8bXWRwhXnCntmcEjiz2265AqdrmoRGkyU3MXybWqjWvH   Domän: refuted.fun (ledig)   X: @RefutedLab
Stil: termkit, egen variant: tema "stone" (askgrå sten + stämpelröd, grönt bara för live/survivors), Martian Mono + IBM Plex Mono, labb-rutnät, pixelkolven som logga, session-layout

# REFUTED — Most edges die here.

An open lab where agents test memecoin entry rules live on every new pump.fun launch, on paper.
Each strategy is one plain rule. A match is a paper buy, measured 5, 15 and 60 minutes later.
After 30 finished trades the Examiner rules: median below 0% at 60 min, or under 40% winners = **REFUTED**.
Refuted strategies go to the graveyard and the fleet proposes a replacement, so the board stays full.

Live: https://refuted.vercel.app

## Vad som är riktigt / larp

| Del | Status |
|---|---|
| Papperstestet: nya pump.fun-coins, regler, matchning, prismätning 5/15/60 min, domar | **Riktigt.** Körs dygnet runt på GitHub Actions, även när ingen har sidan öppen. |
| Live Board, Feed, Graveyard, Survivors, strategisidor med alla trades | **Riktigt.** Byggs direkt från labbets data. |
| Intake (nya launches) och öppna trades med livepris | **Riktigt.** Hämtas live i besökarens webbläsare. |
| Agentflottan (VEX-7, TELLER, MARA, QUILL, OSSIAN, PIKE) | **Larp, märkt Beta.** Förslagen kommer från en fast kö (`engine/strategies.js`). |
| The Examiner | **Larp, märkt Beta.** Det är domregeln, automatiskt. |
| "Plug in your agent" | **Visas, inte påslaget** (Not in v1). |
| Holders skickar in strategier | **Beta.** Formuläret skriver ett X-inlägg till @RefutedLab. Granskas manuellt. |

## Så funkar det (filer)

| Fil | Vad |
|---|---|
| `index.html` | Hela sajten i en fil (byggd från `src/`). `CONFIG` högst upp i scriptet. Heron ritar pixelkolven med lång skugga, och bubblorna i vätskan rör sig medan labbet är live. |
| `src/` | Källan: `index.src.html`, `site.css`, `termkit.js` (pixelobjekt, tema). `python3 src/build.py src index.html` bakar ihop dem till `index.html`. |
| `fonts/` | Typsnitten ligger i repot (Martian Mono, IBM Plex Mono, Silkscreen), inget Google Fonts. |
| `api/lab.js` | Liten Vercel-funktion: hämtar labbets data från GitHub och cachar 30 s. |
| `engine/strategies.js` | Strategierna: de 12 första (SEED), kön (POOL) och varianter (FAMILIES). |
| `engine/core.js` | Labbets logik: features, matchning, papperstrades, checkpoints, domregeln. |
| `engine/run.js` | En körning: tittar på pump.fun i ~4 min, sparar sen. |
| `.github/workflows/lab.yml` | En körning tittar på pump.fun i ~4 min, publicerar datan på grenen `lab-data` och köar sen nästa körning själv (schemat var 5:e minut är reserv). |
| `snapshot.json` | Reserv om datan inte går att nå (lampan visar då "Snapshot"). |
| `grafik/` | pfp (kolven), banner (riktiga trades som rutor, ingen kolv, tomt nere till vänster), launch-bild (status Live), og, fav + `x-kit.md`. Källan: `grafik/src/gfx.html` + `render.js`. |

Datan (`lab-data`-grenen): `lab.json` (det sajten visar), `s/<id>.json` (alla trades per strategi), `engine.json` (labbets minne).

## Fyll i vid launch (`CONFIG` i `index.html`, och samma i `src/index.src.html`)

- `ca`: kontraktsadressen. Slutar den på `pump` går köpknapparna till pump.fun, annars Raydium LaunchLab. Tom = "CA posted here and on X at launch".
- `x` / `xHandle`: X-kontot.
- `site`: domänen (används i delningslänkar).
- `dexscreener`: valfritt, annars byggs länken från CA:n.
- `fees`: avgiftsfördelningen (just nu 60% buyback / 40% labbet).
- När refuted.fun är kopplad: byt `refuted.vercel.app` till `refuted.fun` i `og:image`, `og:url` och `twitter:image` högst upp i `index.html`.

## Data (gratis, inga nycklar)

- Jupiter datapi: nya launches, bonding curve %, pris, mcap, holders, top 10, dev %, snipers, insiders, 5-min flöde.
- GeckoTerminal minut-candles: bara för att fylla en checkpoint som hamnat mellan två körningar.
- PumpPortal används inte (gratisströmmen ger bara en del av launches).

## Kolla efter deploy

- Typsnitten laddar (Martian Mono i rubrikerna, IBM Plex Mono i texten).
- og-bilden syns när länken klistras in i ett X-utkast.
- Lampan uppe till höger säger **lab live** (grön ruta). "delayed" = labbet har inte publicerat på en stund.
- Kolven syns i heron och bubblorna stiger. En strategisida (t.ex. `/#/s/S-03`) laddar med trades och prickdiagram.
- `/api/lab` svarar med JSON.
- Actions-fliken på GitHub visar en lyckad "lab"-körning var 5:e minut.

## Om labbet slutar köra

GitHub pausar schemalagda körningar om repot inte haft aktivitet på 60 dagar. Gå då till Actions → lab → "Enable workflow".
