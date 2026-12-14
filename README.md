# Workshop: Spec-Driven Development met Squad

Bouw stap voor stap een To-Do-app met TanStack Start. Je werkt met een team van
AI-agents van [Squad](https://github.com/github/squad): een architect met een
zwaarder model en uitvoerende agents met een lichter model. Met
[OpenSpec](https://openspec.dev/) leg je eerst vast **wat** de app moet doen;
TanStack Intent levert versiegebonden frameworkkennis en
helpt agents de TanStack-richtlijnen voor de geïnstalleerde packages te
vinden.

## Wat je bouwt

Een persoonlijke To-Do-app voor één gebruiker in één browser. Taken worden
lokaal opgeslagen; er zijn geen accounts, serverdatabase of synchronisatie.
De volledige scope en voorbeelden staan in de
[productopdracht](workshop/opdracht.md). Je maakt de app tijdens de workshop;
de repository bevat geen vooraf gebouwde app of Squad-team.

## Wat je leert

| Onderwerp | Wat je ermee oefent |
| --- | --- |
| **Spec-Driven Development** | Leg vooraf vast wat de app moet doen en hoe je controleert of die aan de verwachtingen voldoet. |
| **OpenSpec** | Leg productgedrag vast in reviewbare changes en scenario's. |
| **Squad** | Verdeel werk over rollen die vanuit de goedgekeurde change samenwerken. |
| **TanStack Intent** | Vind frameworkinstructies die passen bij de geïnstalleerde versie en laad alleen wat relevant is voor de taak. |

De specificatie is de afspraak, niet de chatgeschiedenis of de code. Als
tijdens het bouwen een eis ontbreekt of verandert, bespreek je die als
product owner en werk je eerst de OpenSpec-change bij. Daarna volgt review en
goedkeuring vóór codewijzigingen.

## Workshop in één oogopslag

| Fase | Wat gebeurt er |
| --- | --- |
| **1 · Omgeving** | Controleer CLI's en initialiseer OpenSpec en Squad. |
| **2 · Squad samenstellen** | Beoordeel rollen, modelvoorkeuren en teamafspraken. |
| **3 · Specificeren, bouwen en draaien** | Review de OpenSpec-change, maak de TanStack-starter, implementeer en verifieer de app. |
| **4 · Review en vervolg** | Beoordeel bewijs en risico's; behandel nieuw werk opnieuw spec-first. |

De volgorde voorkomt dat agents gedrag of scope zelf invullen: eerst intentie
en menselijke goedkeuring, daarna implementatie en onafhankelijke controles.
Je houdt zelf controle over tool- en terminaltoestemmingen.

## Begin hier

1. Clone deze repository en open een terminal in de repositoryroot.
2. Volg de [workshop](docs/workshop.md) in volgorde. Reken op circa 1 uur,
   afhankelijk van installatie, modellen en wachttijden.
3. Gebruik de [productopdracht](workshop/opdracht.md) als uitgangspunt voor
   de specificatie; bouw de app tijdens de workshop zelf.

Je hebt een GitHub-account met toegang tot Copilot CLI en geschikte modellen,
internet, Git, Node.js 26 en pnpm 10 of nieuwer nodig. De workshop leidt je
door het installeren van OpenSpec en Squad.

De repository bevat bewust nog geen applicatie of vooraf ingevuld Squad-team:
die maak je zelf aan, zodat je elke stap kunt volgen en begrijpen.
