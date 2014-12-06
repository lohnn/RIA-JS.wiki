## Yes!
Nu är jag igång, motorn brummar och allt har börjat röra sig!

Tänkte att det kanske är lika bra att skriva lite undan för undan så att jag slipper komma ihåg allt jag gör i efterhand! :D

### Såååå, vad har jag hunnit få gjort nu då? (datum vid skrivande stund är 30/11 -14)
Jag har börjat modellera hur själva appen ska se ut när den väl kommer igång. Så jag har med andra ord suttit med HTML och CSS (eller ja, egentligen less, men w/e). Nu börjar jag känna mig nöjd med ungefär hur appen ska se ut, så nästa steg är att göra sidan i React!

Oooh, och förresten! Den nya koden ligger på branchen [CashRegister](https://github.com/lohnn/RIA-JS/tree/CashRegister).

### Hmm, se där! Redan kommit en bit på nästa steg, datum samma som ovan, bara lite senare på kvällen ;)
Nuså har jag layoutat allt i React och håller på att skapa funktionaliteten för det. Tror jag fått någorlunda kläm på hur jag ska implementera allt dynamiskt, och har redan kommit en bra bit på vägen! Kvittot är, såvitt jag kan räkna ut, dynamisk nu. (Ja, förutom att jag bara läser den ur en statisk variabel än så länge då ;))

Nä nu är det nog dags för sängen! Lohnn out!

### Datum är nu 01/12 -14 och klockan är 09.55
och jag har precis gjort listan på produkter till att läsa från objekt. Jag har dessutom mergat in i gh-pages, så vill man se hur appen ser ut just nu så går det att kolla där! :D

### Datum som ovan, senare på dagen.
Stötte på stora problem med att få rätt funktion att kallas med rätt scope när jag trycker på produkt. Detta problemet satt jag nog och klurade på i säkert 3-4 timmar! :O Efter mycket om och men lyckades jag! Då har jag lärt mig att mata med "thisArg"-argumentet till arrayers foreach-loopar. Vet dock inte om lösningen är helt optimal, men det känns som att jag är någorlunda nära iallafall. (Och det funkar, så det är ju alltid bra).

### 02/12:
Här hade vi en rolig bugg som gjorde att om jag lade till en produkt som redan finns (och inte var första produkten i kvittot) så lades den till som en ny produktrad, när den egentligen skulle lagt till en på den existerande raden. Här lärde jag mig hur man ska skriva arrayers every-loop (jag använde den fel till en början, då jag inte förstod att man måste returnera true ifall man vill att den ska loopa igen)

### 03/12: Firebase på väg!
Nu har jag flyttat produktlistan till molnet, den finns nu uteslutande på Firebase! Inga större problem, jag använde mig lite av fel Firebase-länk först, men det var ett problem som inte tog så lång tid att hitta och lösa. (Hade inte så mycket tid att jobba på RIA-kursen idag).

### Okej, nu vet jag inte längre vilka dagar som var vilka... Men i allafall!
Jag JSX-ifierade min React-kod, så jag kör inte längre React.DOM utan använder istället JSX (David verkade väldigt mån om att jag borde köra det) ;)

Jag försöker dela upp koden i moduler, så jag har satt den produktrelaterade koden såsom kvitto och produktdefinitionerna i en egen fil.

Jag håller på att flytta kvittot till Firebase, men jag har lite svårt att visualisera mig hur jag bäst borde använda den än. Krävs lite tankearbete här nu.