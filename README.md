# Ritualresan – heliga platser, ritualer och skrifter

Heliga platser, ritualer och levnadsregler i kristendom, islam och judendom. Religionskunskap åk 4–6: fråga, tre kort, en bild som ritas i koden och en röst som läser upp.

![Ritualresan – heliga platser, ritualer och skrifter](public/kort.png)

**Spela:** https://ritualresan.skolappar.org · **På Skolappar:** [skolappar.org/app/ritualresan](https://www.skolappar.org/app/ritualresan) · öppen källkod (MIT)

## Om appen

Ritualresan är en frågesportsapp i religionskunskap för åk 4–6. Varje fråga har tre svarskort och en bild ovanför som ritas i koden: tre hus (synagoga, moské och kyrka), ett ritualbord med ljus, bröd och bönematta, eller tre skrifter (tora-rulle, koran och bibel).

Appen har tre nivåer med fem uppgifter i varje. Nivå 1 handlar om heliga platser och rum: vilken byggnad som hör till vilken religion, Klagomuren i Jerusalem och Kaba i Mekka, och varför man tar av sig skorna i moskén. Nivå 2 handlar om ritualer och högtider: ramadan och eid al-fitr, sabbaten från fredag kväll, pesach som minner om uttåget ur Egypten och nattvarden i gudstjänsten. Nivå 3 handlar om levnadsregler och skrifter: kosher (kashrut) och halal, Torans fem Moseböcker, Koranen som Guds ord på arabiska och liknelserna i evangelierna, som den om den barmhärtige samariten.

Ett fel kostar ingenting. Efter första felet får eleven en ledtråd, efter det andra lyser rätt kort upp med en förklaring som både skrivs och läses upp, så att eleven får själva tankegången och inte bara rätt bokstav. En stjärna delas ut när svaret är rätt på första försöket; en nivå ger fem stjärnor och hela resan femton.

Alla bilder ritas i koden, utan foton och utan figurer från andra. Frågan står skriven och läses också upp med förinspelad röst (röst: omni, attribution i appen), så appen fungerar i ett tyst klassrum. Ingen inloggning, ingen reklam, inga länkar ut och inga uppgifter om barn.

Lgr22, religionskunskap åk 4–6: ”Ritualer och religiöst motiverade levnadsregler samt heliga platser och rum i kristendom, islam och judendom.” och ”Centrala tankegångar med koppling till ritualer, levnadsregler och heliga platser inom kristendom, islam och judendom, till exempel som de uttrycks i berättelser i Bibeln och andra religiösa urkunder.” Appen tränar att känna igen och skilja på platser, ritualer och regler i de tre religionerna och att veta vad de betyder.

## Läroplanen

Ritualresan följer Lgr22 och tränar det här centrala innehållet:

- **Religionskunskap, åk 4–6 – Religioner och andra livsåskådningar:** Ritualer och religiöst motiverade levnadsregler samt heliga platser och rum i kristendom, islam och judendom. (RE.4-6.1.2)
- **Religionskunskap, åk 4–6 – Religioner och andra livsåskådningar:** Centrala tankegångar med koppling till ritualer, levnadsregler och heliga platser inom kristendom, islam och judendom, till exempel som de uttrycks i berättelser i Bibeln och andra religiösa urkunder. (RE.4-6.1.3)

## Om Skolappar

Ritualresan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Ritualresan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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
