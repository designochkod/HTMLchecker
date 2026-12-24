# HTMLchecker
En webbaserad HTML-kontroll som låter dig klistra in kod, välja en HTML-fil eller ange en webbadress. Verktyget kontrollerar koden med biblioteket html-validate och visar fel, varningar och informationsmeddelanden. Långt från perfekt, men en början.

![GUI av HTML Checker](HTMLchecker1.png)
![GUI av HTML Checker](HTMLchecker2.png)
![GUI av HTML Checker](HTMLchecker3.png)
![GUI av HTML Checker](HTMLchecker4.png)

## Funktioner
- **Klistra in kod:** skriv eller klistra in HTML direkt i kodfältet.
- **Välj fil:** ladda in en HTML-fil från din enhet.
- **Ange webbadress:** försök hämta HTML från en webbplats och kontrollera den.
- **Två kontrollnivåer:** välj rekommenderade regler eller ett striktare standardläge.
- **Tydliga resultat:** meddelanden visas med allvarlighetsgrad och, när det finns, rad- och kolumnnummer.
- **Exempelkod:** fyll kodfältet med en enkel HTML-sida.
- **Teckenräknare:** visar hur många tecken som finns i kodfältet.
- **Snabbtangent:** tryck `Ctrl + Enter` på Windows/Linux eller `⌘ + Enter` på Mac för att starta kontrollen.
- **Rensa:** töm kodfält, vald fil, webbadress och resultat.

## Kom igång
Det här skriptet är en del av en webbsida. Det behöver HTML-element med de ID:n och klasser som skriptet använder, till exempel `#markup`, `#validate-button` och `#results`.

1. Lägg skriptet i HTML-sidan, eller länka till det som en JavaScript-modul.
2. Se till att sidans HTML innehåller alla fält, knappar och resultatytor som skriptet använder.
3. Öppna sidan i en modern webbläsare.
4. Klistra in HTML, välj en fil eller ange en webbadress.
5. Klicka på **Kontrollera**.

Skriptet importerar `html-validate` från `esm.sh`, så webbläsaren behöver internetåtkomst för att hämta biblioteket.

## Kontrollnivåer
- **Rekommenderat läge:** använder `html-validate:recommended`.
- **Strikt läge:** använder `html-validate:standard`.

Båda lägena använder `html5` som elementkonfiguration. Resultatet beror därför på vilket läge som valts och vilka regler biblioteket rapporterar.

## Begränsningar
- **Hämtning av webbadresser kan misslyckas.** En webbplats kan blockera förfrågningar från webbläsaren, exempelvis genom CORS-inställningar. Då kan sidan inte hämtas för kontroll.
- Verktyget försöker läsa in HTML-källan från webbadressen. Det kör inte sidans JavaScript för att kontrollera innehåll som skapas dynamiskt.
- Skriptet innehåller gränssnittstexter på svenska.
- Den här README:n beskriver funktionerna som framgår av JavaScript-koden. Den fullständiga webbsidan behöver också HTML och CSS för själva gränssnittet.

## Bibliotek
- [`html-validate`](https://html-validate.org/) – kontrollerar HTML mot valda regler.
- Biblioteket laddas som en webbläsarmodul från `esm.sh`.
