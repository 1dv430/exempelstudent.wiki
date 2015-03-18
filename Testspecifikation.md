Testspecifikationen listar helt enkelt de testfall som skall genomföras för att testa ett eller flera krav, samt beskriver allmänt vad som krävs för att genomföra ett olika systemtester. Testfallen kan antingen vara en del av testspecifikationen eller separata dokument i sig.

Testspecifikationen bör innehålla:

* Allmänna testprocedurer
* Systemtester med referenser till testfall
* Testfall

Ett systtemtest är helt enkelt en lista av testfall med syfte att testa något specifikt, t.ex. ett baskrav, särskild vikt bör läggas vid kvalitétskrav då dessa ofta är resurskrävande och svåra att testa.

Ett testfall bör innehålla:

* Referens till vilket eller vilka krav som testas
* Indata specifikation, d.v.s. vilken indata skall användas
* Utdata specifikation, d.v.s. vilken utdata förväntas
* Steg för steg beskrivning hur testfallet genomförs (har man ett användningsfall så har man redan detta.)

Målet är att en oberoende testare skall kunna genomföra och avgöra om avgöra om testet är lyckat eller inte. Glöm inte heller att testning inte enbart är ett mekaniskt arbete, försök att vara kreativa era testfall och hitta kluriga situationer som ni inte tänkt på.

Några angreppssätt för testning är:

* Testfall skrivs med hjälp av kraven, lämplig indata och förväntad utdata specas. Testar så att systemet har den förväntade funktionaliteten ofta hittar man även svagheter i kraven när denna typ av testfall skrivs.
* Negativ testning – “olämplig indata” specas och förväntade felmeddelanden specas. Testar det man inte ska kunna göra i systemet även detta ger ofta upphov till förbättrade och nya krav (t.ex. krav för felhantering)
* Automatiserad testning, kod skrivs som testar den kod som finns i systemet automatiskt. Testar att funktionerna i koden fungerar som tänkt. Finns även “robotar” som testar automatiskt via användargränssnittet t.ex. selenium.
* Explorativ testning, testaren använder systemet och loggar vad han gör, om något oväntat dyker upp kan sedan ett testfall skapas med hjälp av loggen. Kan också ge en lista med förbättringspunkter och inte bara buggar.
* Stresstestning, systemet testas under extrema förhållanden (t.ex. väldigt mycket data, väldigt många användare, väldigt lite minne etc) för att se hur systemet reagerar under dessa omständigheter. Avslöjar ofta problem som kan vara svåra att hitta annars.
* Användartester – slutanvändare får använda systemet för att utföra sina tänkta uppgifter. Problem och kommentarer som uppkommer tas till vara. Kan används för att utvärdera användarvänlighet eller att jämföra olika tillvägagångssätt (A/B – testning). I detta projekt kan användartester göras så enkelt som att låta en eller flera kamrater använda systemet.

Testning över lag är ett svårt område och det kan alltid finnas buggar i ett system. Ett tecken på att man inte testar bra är att man inte hittar några buggar. Arbeta kontinuerligt med testningen, prioritera testning av riskfyllda delar och vänta inte med testning till slutet!
