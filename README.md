# Kolkretsen – kolets kretslopp

Kolkretsen – kolets kretslopp is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kolkretsen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kolkretsen

> Följ en kolatom genom kolets kretslopp i naturen, samhället och kroppen. Vid varje fråga trycker du på den station dit kolet tar vägen och atomen flyttar dit.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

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

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
