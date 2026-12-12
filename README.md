# Elevrådet

Elevrådet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://elevradet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/elevradet

> Demokrati för åk 4–6: klassen ska bestämma något och du leder omröstningen – lyssna på alla, rösta, räkna rösterna och avgör vad som händer när det blir lika.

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

Demokrati för åk 4–6: klassen ska bestämma något och du leder omröstningen – lyssna på alla, rösta, räkna rösterna och avgör vad som händer när det blir lika.

![Elevrådet](public/kort.png)

**Spela:** https://elevradet.skolappar.org · **På Skolappar:** [skolappar.org/app/elevradet](https://www.skolappar.org/app/elevradet) · öppen källkod (MIT)

## Om appen

Elevrådet tränar demokratins beslutsgång i samhällskunskap åk 4–6. Ett beslut i taget: klassen har två eller tre förslag och fyra till sex elever som säger sin mening, en i taget. Varje rad skrivs och läses upp, och en prick fylls i för varje röst. Eleven trycker Rösta, rösterna räknas upp på förslagen, och sedan trycker eleven på det kort som blir beslutet.

Nivå 1 har alltid en tydlig majoritet, så eleven ser att flest röster vinner. Nivå 2 slutar lika och då avgör lotten – inte ålder, inte den som låter mest. Nivå 3 vänder på regeln: några frågor får inte avgöras med röst, för att alla barn har samma rättigheter.

Rätt svar ger en stjärna och en förklaring som skrivs ut och läses upp. Fel svar kostar ingen stjärna: eleven får en ledtråd, och efter två försök pulserar rätt kort. Nio beslut i tre nivåer, ungefär fem minuter för en hel runda.

Fakta är hämtad från barnkonventionen (artikel 2 om icke-diskriminering och artikel 31 om lek och fritid) och brottsbalken 8 kap. 1 § om stöld. Källan står i appens vuxenavsnitt.

Lgr22, samhällskunskap åk 4–6: "Vad demokrati är och hur demokratiska beslut fattas. Hur individer och grupper kan påverka beslut, genom att rösta i allmänna val och till exempel genom elevråd i skolan eller genom att skapa opinion i sociala medier." (SH.4-6.3.1)

## Läroplanen

Elevrådet följer Lgr22 och tränar det här centrala innehållet:

- **Samhällskunskap, åk 4–6 – Beslutsfattande och politiska idéer:** Vad demokrati är och hur demokratiska beslut fattas. Hur individer och grupper kan påverka beslut, genom att rösta i allmänna val och till exempel genom elevråd i skolan eller genom att skapa opinion i sociala medier. (SH.4-6.3.1)

## Om Skolappar

Elevrådet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Elevrådet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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
