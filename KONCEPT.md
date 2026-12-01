# KONCEPT – Kotten och klossarna

**Mål (en sak):** barnet ska känna igen de fyra geometriska kropparna – klot, kon, cylinder,
rätblock – och kuben, och skilja dem på egenskaper, inte på färg.

**Målgrupp:** FK–2 (innehållet är åk 1–3 geometri). Spelbart utan att kunna läsa.

**Kärnmekanik (touch först):** frågan läses upp (sv-SE). Tre stora klossar står på skärmen;
barnet pekar på den som passar. Rätt kloss lyser guld, Kotten firar och namnet + egenskapen läses
upp. Fel kloss skakar till, Kotten funderar och frågan läses om; efter båda felklossarna lyser
den rätta och spelet går vidare – ingen förlust, ingen game over.

**5-minuterssession:** åtta klossar per runda, ca 3–5 minuter. ”En runda till”-knapp.

**Belöning barnet kan berätta om:** stjärnor och ”8 av 8 rätt”, och att det kan namnen på
klossarna (”klotet kan rulla åt alla håll”).

**Vad barnet lär:** klot (rullar åt alla håll, inga hörn), cylinder (två runda ändar, kan rulla
och stå still), kon (spets och rund bas), kub (sex lika stora sidor), rätblock (sex sidor som inte
är lika stora). Nivå 3 tränar att skilja på par som liknar varandra.

**Lgr22:** MA.1-3.3.2 – ”Grundläggande geometriska tvådimensionella objekt samt objekten klot,
kon, cylinder och rätblock. Egenskaper hos dessa objekt och deras inbördes relationer.
Konstruktion av geometriska objekt.” (ordagrant, Skolverkets syllabus-API)

**Varför det funkar på iPad:** tre kort på rad i liggande läge (kort 273×429 px på 1024×768) och
tre kort i kolumn i stående (338×221 px på 390×844) – inget scroll, inga ord i spelytan, allt
avgörs med ett finger.

## Testplan (mätbara krav)

1. `node verify.mjs`: 90 000 uppgifter, 0 fel. Rätt kloss uppfyller frågans egenskap; ingen
   felkloss gör det; tre olika klossar; svar pekar på rätt; alla frågor används.
2. 0 px scroll (båda axlarna) i 1024×768, 768×1024, 390×844, 1440×900, före och efter Spela.
3. Hela rundan spelas med pekdon: 8/8, stjärnor, prickar, resultatruta.
4. Två felklossar i rad → rätt kloss lyser, namn och egenskap läses upp, spelet går vidare.
5. Ingen inloggning, inga länkar ut, ingen reklam, ingen tredjeparts-CDN förutom kotten.js.
6. Alla fakta kontrollerade mot Lgr22-punkten och mot formlärans grundbegrepp.

## Validering (annan agent)

Se `KONCEPT.md`-bilagan nederst: go/no-go efter kritik.