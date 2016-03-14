``Sprint backlog (iterationsplan) är en detaljerad plan för en iteration, i detta fall en vecka. Den upprättas med input från t.ex. Risklistan, Kravspecifikation, Vision, Testrapport och återkoppling från kund/slutanvändare. Denna plan uppdateras och skattas kontinuerligt under iterationen/sprinten. En grafisk status (burndownchart) kan göras om det tillför någon intressant information. Då iterationsplanen och framför allt tidsskattningar och burndownchart skall hållas uppdaterade kontinuerligt så är det ganska smidigt att antingen dela iterationsplanen i två dokument (ett för text och ett kalkylark) eller bara ha det i ett kalkylark. Att klara av att rapportera sin tid är ett obligatoriskt moment i kursen. Rapporter i efterhand godkännes ej! Slarva inte med detta!!

Din sprint backlog bör innehålla:

* Analys av föregående iteration; en kort text kring vad som gick bra och vad som inte gick så bra.
* Tidsrapport – skattad vs. verklig tid för varje mål, totalt arbetad tid i iterationen och projektet.
* Mål för iterationen i form av nedbrutna och tidsskattade krav från kravspec.
* Burndownchart – ej obligatoriskt

### Enkelt exempel
**Sprint backlog v4**
**Analys av föregående iteration.**
Man kan nu göra inlägg i bloggen och texten i dessa kan formateras. Dock tog det lite längre tid än förväntat (framförallt valideringen) och därför har funktionaliteten för likes flyttats fram till denna vecka. Hade även lite problem med att få leveransen att fungera till driftsmiljön, men det visade sig vara ett lösenord till databasen som var fel, så jag ska nu ha samma lösenord i min lokala installation som på webhotellet så att settingsfilen inte behöver ändras.

####Tidsrapport

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
|2 – Skapa blogginlägg |Skapa formulär för att skriva ett inlägg|Klart|5|8|
|2 – Skapa blogginlägg |Validering av inlägg|Klart|1|5|
|2 – Skapa blogginlägg |Fixa formatering (fetstil, kursiv, understrykning)|Klart|8|6|
|3 – Gilla blogginlägg |Gör grafik för like knapp|Ej påbörjat|2| |	
|…|…|…|…|…|
| | |Summa|19|24|
| | |Tid sedan föregående iteration| |46|
| | |Tid totalt i projektet| |70|

###Mål
Syftet med denna iteration är att en inloggad användaren ska kunna gilla ett inlägg. Leverans till driftsmiljön skall också gå smidigare.

|Krav|Uppgift|Status|Skattad tid|Verklig tid|
|----|-------|------|----------:|----------:|
||Sätt samma lösenord på databsen i utvecklingsmiljö som på webbhotellet|-|1||	
|3 – Gilla blogginlägg|Gör grafik för like-knapp|-|2||	
|3 – Gilla blogginlägg|Visa antalet likes på ett inlägg|-|2||	
|3 – Gilla blogginlägg|Klickbar like knapp på inlägg|-|4||	
|…|…|…|…|…|
|||Summa|19||
|||Tid sedan föregående iteration||70|
|||Tid totalt i projektet||70|