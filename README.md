# Kotten och stubben

Peka på platsen där Kotten ska stå – på stubben, under bänken, bredvid stenen eller mellan två saker. Bilden visar målet och frasen läses upp.

![Kotten och stubben](public/kort.png)

**Spela:** https://kottenstubben.skolappar.org · **På Skolappar:** [skolappar.org/app/kottenstubben](https://www.skolappar.org/app/kottenstubben) · öppen källkod (MIT)

## Om appen

Kotten och stubben är ett lägesordsspel i matematik för åk 1–3. Kotten ska stå någonstans i skogen: på stubben, på bänken, på stenen, bredvid stenen, under bänken eller mellan två saker. Målkortet längst upp visar en liten bild av den platsen, frasen skrivs ut och läses upp på svenska, och barnet pekar på platsen i den stora bilden. Kotten hoppar dit och firar om det stämmer. Fel svar kostar inget – Kotten funderar, går tillbaka till sin plats och barnet får en ny chans; efter två försök pulserar rätt plats. Nivå 1 tränar på och bredvid, nivå 2 lägger till under bänken och nivå 3 två mellan-platser, där barnet måste hålla två saker i huvudet samtidigt. Sex uppgifter per runda och en runda till-knapp. Alla figurer ritas i koden – inga bildfiler, inga konton, ingen reklam och inga länkar ut.

## Läroplanen

Kotten och stubben följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Geometri:** Vanliga lägesord för att beskriva föremåls och objekts läge i rummet. (MA.1-3.3.1)

## Om Skolappar

Kotten och stubben är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lpfö 18 för förskolan, Lgr22 för grundskolan), är gratis att använda och är öppen källkod. Kotten och stubben körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
