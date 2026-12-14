# Productopdracht: mijn taken

Je bouwt een persoonlijke To-Do-app voor één gebruiker in één browser.
Gebruik React en TanStack Start. Sla taken lokaal op in `localStorage`; er is
geen account, serverdatabase of synchronisatie tussen apparaten.

## Minimale producteisen

- De gebruiker kan een taak met een titel toevoegen, afgerond maken, weer
  openzetten en verwijderen.
- Een titel wordt aan beide uiteinden getrimd; een lege titel wordt geweigerd
  met een zichtbare melding. Meerdere taken mogen dezelfde titel hebben.
- Elke taak heeft een eigen stabiele identificatie, titel en voltooiingsstatus.
  Nieuwe taken zijn open. Acties op één taak wijzigen andere taken niet.
- De lijst toont de taken en hun status, ook na een browserrefresh. Een lege
  lijst heeft een duidelijke lege toestand.
- Interactieve bediening heeft toegankelijke namen en is met het toetsenbord
  te gebruiken.
- De pagina mag niet crashen tijdens server-rendering: browseropslag is
  uitsluitend in de browser beschikbaar. De opgeslagen taken verschijnen na
  het laden in de browser.
- Als opgeslagen data ongeldig is of lezen/schrijven mislukt, krijgt de
  gebruiker een zichtbare foutmelding. Overschrijf onleesbare data niet
  stilzwijgend; bedenk en specificeer met de deelnemer hoe herstel werkt.

## Buiten scope

Inloggen, accounts, synchronisatie, deadlines, bewerken van titels en
serveropslag. Voeg ze niet toe zonder een nieuwe of aangepaste change.

## Voorbeelden om in scenario's om te zetten

1. Voeg `  Melk kopen  ` toe: de lijst toont `Melk kopen`; na refresh staat
   die taak er nog.
2. Voeg twee taken met dezelfde titel toe; rond er één af en verwijder die.
   De andere blijft ongewijzigd bestaan.
3. Probeer een titel met alleen spaties toe te voegen: geen taak erbij en een
   zichtbare melding.
4. Maak een taak af, refresh, en zet hem weer open.
5. Maak de opslag ongeldig of blokkeer opslag: de app meldt het probleem en
   overschrijft onleesbare data niet stilzwijgend.

