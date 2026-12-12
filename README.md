# Kotten och klossarna

Lyssna på frågan och peka på rätt kloss: klot, kub, rätblock, cylinder eller kon. Inget måste läsas – frågan läses upp på svenska. Tränar geometriska kroppar, åk 1–3.

![Kotten och klossarna](public/kort.png)

**Spela:** https://kottenklossarna.skolappar.org · **På Skolappar:** [skolappar.org/app/kottenklossarna](https://www.skolappar.org/app/kottenklossarna) · öppen källkod (MIT)

## Om appen

Kotten har hittat en låda med klossar i trädhuset. Varje runda får barnet en fråga uppläst på svenska och tre klossar att välja mellan.

Peka på den kloss som frågan handlar om. Stämmer det lyser klossen, Kotten firar och klossens namn och egenskap läses upp: ”Rätt! Det är klotet. Klotet har inga hörn och kan rulla åt alla håll.” Är det fel händer inget farligt – Kotten funderar, frågan läses om, och efter båda felklossarna lyser den rätta.

- Nivå 1: klossens namn – peka på klotet, kuben, cylindern, konen eller rätblocket.
- Nivå 2: en egenskap – vilken kan rulla åt alla håll, vilken har en spets, vilken har sex lika stora sidor, vilken har två runda ändar, vilken har inga hörn, vilken kan man stapla?
- Nivå 3: skilj på lika par – kub mot rätblock, kon mot cylinder, och vilken som både kan rulla och stå still.

Åtta klossar per runda, ungefär 3–5 minuter. Prickar och stjärnor visar hur det går, och resultatrutan säger hur många av åtta som blev rätt. Högtalarknappen läser om frågan, ljudknappen stänger av både tal och ljud.

Tränar Lgr22 MA.1-3.3.2: ”Grundläggande geometriska tvådimensionella objekt samt objekten klot, kon, cylinder och rätblock. Egenskaper hos dessa objekt och deras inbördes relationer.”

## Läroplanen

Kotten och klossarna följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Geometri:** Grundläggande geometriska tvådimensionella objekt samt objekten klot, kon, cylinder och rätblock. Egenskaper hos dessa objekt och deras inbördes relationer. Konstruktion av geometriska objekt. (MA.1-3.3.2)

## Om Skolappar

Kotten och klossarna är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten och klossarna körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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
