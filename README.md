# Kolkretsen – kolets kretslopp

Följ en kolatom genom kolets kretslopp i naturen, samhället och kroppen. Vid varje fråga trycker du på den station dit kolet tar vägen och atomen flyttar dit.

![Kolkretsen – kolets kretslopp](public/kort.png)

**Spela:** https://kolkretsen.skolappar.org · **På Skolappar:** [skolappar.org/app/kolkretsen](https://www.skolappar.org/app/kolkretsen) · öppen källkod (MIT)

## Om appen

Kolkretsen tränar kolatomens egenskaper och kretslopp i kemi åk 7–9 (Lgr22 KE.7-9.1.5). Kretsloppet ritas som fem stationer runt en ring, och eleven följer en kolatom mellan dem: nivå 1 naturen (fotosyntes, föda, cellandning, nedbrytning till humus, havets upptag), nivå 2 samhället (fossila bränslen i marken, förbränning i kraftverket, cementfabriken, skogen som kolsänka, havets upptag) och nivå 3 kroppen (maten, blodet, cellandningen i cellerna, lungorna, utandningsluften). Rätt svar flyttar atomen och ritar upp den väg den gått, så hela kedjan syns på skärmen. Fel kostar ingen stjärna: första felet ger en riktad ledtråd, andra felet visar rätt bricka med puls. 15 uppgifter, 15 stjärnor, 55 förinspelade röstfiler, ingen talsyntes, inga konton, ingen reklam och inga länkar ut.

## Läroplanen

Kolkretsen följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 7–9 – Kemin i naturen, i samhället och i människokroppen:** Kolatomens egenskaper och kretslopp i naturen, i samhället och i människokroppen. (KE.7-9.1.5)

## Om Skolappar

Kolkretsen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kolkretsen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
