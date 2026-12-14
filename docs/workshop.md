# Workshop: bouw een To-Do-app met OpenSpec en Squad

Volg de stappen in volgorde. Je begint met deze workshoprepository zonder
appcode en eindigt met een werkende To-Do-app die een team van AI-agents heeft
gebouwd op basis van een door jou beoordeelde specificatie. De productopdracht
blijft de [To-Do-use-case](../workshop/opdracht.md); OpenSpec beschrijft het
gewenste gedrag en Squad verdeelt het werk. TanStack Intent maakt
versiegebonden frameworkkennis beschikbaar voor de implementatie.

## Zo gebruik je deze handleiding

| Markering | Waar je typt |
| --- | --- |
| **Terminal** | In een shell vanuit de repositoryroot, tenzij anders vermeld |
| **Copilot** | In de interactieve Copilot CLI-sessie met Squad |

De opdrachten en prompts maken bestanden en teamleden tijdens de workshop
aan; ze zijn niet vooraf klaargezet. Bekijk de gegenereerde artefacten voordat
je verdergaat. Deelnemers zijn product owners: agents stellen voor, maar jij
bepaalt scope, acceptatiecriteria en goedkeuring. Start Copilot zonder
`--yolo` en beoordeel tool- en terminaltoestemmingen zelf.

Na elke generatie staat hieronder een commitcheckpoint. Stage eerst alleen de
bestanden die bij die stap horen en bekijk ze met `git diff --cached`: gewone
`git diff` toont nieuwe, nog niet gestagede bestanden niet. Commit pas nadat
je de volledige diff hebt gecontroleerd.

---

# Fase 1 · Omgeving

## Stap 1: controleer en installeer de tools

**Terminal:**

```bash
node --version
pnpm --version
git --version
copilot --version
```

Gebruik Node.js **26.x** en pnpm 12 of nieuwer. Installeer zo nodig pnpm
volgens de [pnpm-installatiehandleiding](https://pnpm.io/installation).
Installeer of update de [Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/install-copilot-cli)
en meld je aan. Je account moet toegang hebben tot de modellen die je wilt
gebruiken.

Installeer of update OpenSpec en Squad:

```bash
pnpm add -g @fission-ai/openspec@latest @bradygaster/squad-cli@latest
openspec --version
squad --version
```

Deze workshop gebruikt OpenSpec 2 en de actuele Squad CLI. Referentieversies:

| Tool | Versie |
| --- | --- |
| Node.js | 26.15.0 |
| pnpm | 12.29.0 |
| Git | 2.50.1 |
| GitHub Copilot CLI | 1.0.125 |
| OpenSpec | 2.4.1 |
| Squad | 2.0.0 |

Versies veranderen; noteer wat je daadwerkelijk gebruikt. Als pnpm geen
globale bin-directory vindt, volg de aanwijzingen van `pnpm setup` en start
een nieuwe terminal. Raadpleeg bij problemen de
[OpenSpec-installatiehandleiding](https://openspec.dev/docs/installation)
en de [Squad-installatiehandleiding](https://github.github.com/squad/docs/get-started/installation/).

**Wat dit doet:** je controleert de uitgangssituatie en installeert de twee
CLI's waarmee de volgende stappen OpenSpec en Squad in deze repository
beschikbaar maken.

**Controlepunt:** alle versiecommando's slagen en Copilot CLI is aangemeld.

## Stap 2: initialiseer OpenSpec en Squad

Voer beide initialisaties uit vanuit de repositoryroot:

```bash
openspec init --scope project --tools github-copilot --no-copilot-cloud
squad init
```

Volg eventuele vragen van de CLI's. OpenSpec installeert de project-workflow
en skills. Bekijk de gewijzigde bestanden en gebruik `squad --help` als jouw
CLI andere opties toont.

**Wat dit doet — OpenSpec:** het maakt de workflow voor specificaties en
acceptatiescenario's beschikbaar in deze repository.

**Wat dit doet — Squad:** het richt Squad in de huidige map in. Het:

- maakt de **coordinator** aan, de agent die werk routeert en de afspraken
  bewaakt, in `.github/agents/squad.agent.md`;
- maakt de **`.squad/`-teammap**, waar agents, charters, routeringsregels en
  besluiten worden bijgehouden;
- registreert vier ingebouwde achtergrondagents die bij Squad horen:

  | Agent | Rol |
  | --- | --- |
  | **scribe** | Sessielogger en geheugen: legt vast wat er is gebeurd |
  | **ralph** | Werkbewaker: houdt de werkvoorraad en fasepoorten in de gaten |
  | **rai** | Verantwoordelijke-AI-reviewer: controleert veiligheid, bias en geheimen |
  | **fact-checker** | Kritische tegenlezer: verifieert beweringen en stelt aannames ter discussie |

> Mogelijk vraagt Squad of je **`@copilot`** aan het roster wilt toevoegen.
> Daarmee biedt Squad aan om de Copilot-codingagent als teamlid op te nemen,
> zodat die later issues kan oppakken.

Deze vier zijn functionele rollen met vaste namen en zijn altijd aanwezig.
De gespecialiseerde teamleden — zoals de architect, frontend-engineer,
domein-engineer en tester — zijn nog niet aangemaakt. Die stel je voor in
stap 3.

**Controlepunt:** beide initialisaties zijn voltooid; je weet waar de
OpenSpec-change en Squad-teamartefacten worden opgeslagen.

### Commitcheckpoint: OpenSpec en Squad initialiseren

Bekijk welke bestanden nieuw zijn en stage alleen de output van deze
initialisaties. Laat paden weg die niet zijn aangemaakt:

```bash
git status --short
git add openspec .agents .github .squad
git diff --cached --stat
git diff --cached
git commit -m "Initialize OpenSpec and Squad"
```

De staged diff toont ook de nieuwe bestanden. Controleer die vóór je commit.

---

# Fase 2 · Squad samenstellen

## Stap 3: start de coordinator en stel een team voor

Start een interactieve Copilot CLI-sessie als Squad-coordinator vanuit de
repositoryroot. **Terminal:**

```bash
copilot --agent squad
```

Kies daarna het model voor deze sessie. **Copilot** (typ de slash-opdracht):

```text
/model
```

Kies het sterkste GPT-reasoningmodel dat jouw Copilot CLI aanbiedt; geef
`gpt-6.3-astra` de voorkeur als het beschikbaar is. Stel de hoogste beschikbare
reasoning-inspanning in. Dit is het redeneermodel van de coordinator terwijl
die het team ontwerpt. In stap 4 stel je de blijvende modelvoorkeuren per rol
in.

> Mogelijk vraagt Squad om `git config user.name`. Squad toont dan de
> Git-identiteit die aan commits wordt gekoppeld. Bevestig die als hij klopt,
> of stel zelf een passende naam in; bijvoorbeeld met
> `git config --global user.name "Your Name"`.

Laat de coordinator nu het team samenstellen. **Copilot**, plak de volledige
prompt:

```text
Lees `workshop/opdracht.md` en stel een Squad-team samen om de persoonlijke
To-Do-app met React en TanStack Start te bouwen. Taken worden lokaal in
`localStorage` opgeslagen; de app is voor één gebruiker in één browser.

Richt het team in als proof-of-concept-team, niet als productieteam:
prioriteer snelheid en een werkende demo boven schaal, extra robuustheid of
polish. Behoud alle producteisen uit de opdracht, maar voeg geen features of
productie-infrastructuur toe.

Stel minimaal deze rollen voor en laat squad de namen hiervoor kiezen:
- Architect/OpenSpec-specialist: vaste eigenaar van specificatie, ontwerp,
  taken en review.
- Frontend-engineer: TanStack Start, UI en toegankelijkheid.
- Domein-engineer: takenlogica en browseropslag.
- Tester: één korte happy-path-smoketest; geen edge-case-suite of
  coverage-doel.

OpenSpec is verplicht voor alle productwijzigingen. De
architect/OpenSpec-specialist leidt het werk in volgorde: voorstel en
scenario's, ontwerp, taken, goedkeuring door de deelnemer en daarna pas
implementatie. Vraag alleen om verduidelijking bij echte
productambiguïteit. Voeg geen aparte analyse- of planningsstappen buiten de
OpenSpec-change toe. De rest van het team volgt de goedgekeurde artefacten:
geen planning vóór de specificatie en geen appcode voordat taken bestaan en
de deelnemer de change expliciet heeft goedgekeurd.

Gebruik alleen modellen die mijn Copilot CLI aanbiedt:
- Architect/OpenSpec-specialist: sterkste beschikbare GPT-reasoningmodel;
  geef `gpt-6.3-astra` de voorkeur als het beschikbaar is.
- Frontend- en domein-engineers: beschikbaar GPT-codingmodel; geef
  `gpt-5.3-codex` de voorkeur als het beschikbaar is.
- Coordinator/beheer en tester: snelste geschikte GPT-model.

Meld de werkelijk gekozen modellen en eventuele fallbacks. Leg het teamdoel,
de OpenSpec-poorten en de rolgrenzen blijvend vast in
`.squad/decisions.md` en de relevante agent-charters. Maak nog geen appcode.
Toon het voorgestelde roster, de modelkeuzes en de charters en wacht op mijn
bevestiging.
```

**Wat dit doet:** Squad stelt een roster van gespecialiseerde rollen voor.
De coordinatorprompt legt het teamdoel, de OpenSpec-poorten, de demo-definitie
en modelverdeling vast. Squad kan onverwachte namen aan specialistrollen
geven; die namen kunnen per sessie verschillen. Beoordeel vooral de rollen,
verantwoordelijkheden en grenzen.

## Stap 4: keur het team goed en bekijk wat Squad heeft aangemaakt

Beoordeel eerst het voorgestelde roster: kloppen de rollen, grenzen en
GPT-modelkeuzes met stap 3? Pas het voorstel aan als dat nodig is. Keur het
team pas goed als je tevreden bent. **Copilot:**

```text
Ziet er goed uit. Maak het team aan.
```

**Wat dit doet:** Squad schrijft het team naar de repository. Neem nu de tijd
om de bestanden te openen: teamrollen en afspraken zijn gewone tekst die je
kunt bekijken en aanpassen.

| Bestand | Waarvoor het dient |
| --- | --- |
| `.squad/config.json` | Modelinstellingen per agent en de state-backend |
| `.squad/casting/registry.json` | Actueel roster: rol, agentnaam en actieve status van gecaste specialisten |
| `.squad/casting/history.json` | Geschiedenis van castingkeuzes en rosterwijzigingen, als deze versie het bestand aanmaakt |
| `.squad/agents/<naam>/charter.md` | Rol, verantwoordelijkheden, grenzen en stem van een agent |
| `.squad/agents/<naam>/history.md` | Logboek van beslissingen, uitgevoerd werk en leerpunten van die agent |
| `.squad/routing.md` | Regels voor het routeren van werk naar de juiste agent |
| `.squad/decisions.md` | Blijvende teamafspraken, waaronder POC-doel, OpenSpec-poorten en demo-definitie |
| `.squad/team.md` | Overzicht van de coordinator en het volledige team |

Open in een terminal of editor een paar van deze bestanden:

```bash
cat .squad/team.md
cat .squad/casting/registry.json
cat .squad/agents/*/charter.md
cat .squad/decisions.md
```

Bestanden kunnen per Squad-versie verschillen; bekijk wat jouw installatie
daadwerkelijk heeft aangemaakt. Controleer vooral of `.squad/config.json` de
besproken GPT-modellen aan de juiste agentrollen koppelt. Ontbreken de
voorkeuren, vraag Squad dan om ze persistent toe te voegen zonder bestaande
instellingen te overschrijven:

```text
Sla de goedgekeurde GPT-modelvoorkeuren op in .squad/config.json voor de
gecastete architect/OpenSpec-specialist, uitvoerders, coordinator en tester.
Gebruik alleen modellen die in mijn Copilot CLI beschikbaar zijn en behoud
alle bestaande configuratie. Toon de bijgewerkte instellingen en leg uit hoe
ik bij een spawn het werkelijk gebruikte model en een fallback herken.
```

De registry toont doorgaans alleen de gecaste specialistrollen. De vaste
ingebouwde agents `scribe`, `ralph`, `rai` en `fact-checker` zijn functionele
rollen en worden daarom mogelijk niet in de castingregistry opgenomen; ze
kunnen wel in `team.md` staan. De registry vertelt je snel wie er nu in het
team zit, terwijl het casting-historybestand de wijzigingen in de tijd
bijhoudt.

### Twee handige commando's tijdens de workshop

**Bekijk wat er draait: `/tasks`.** Typ dit in Copilot:

```text
/tasks
```

Dit toont actieve agents en shelltaken. Gebruik het later om te volgen hoe
Squad werk verdeelt.

**Toestemmingen: houd controle.** `/allow-all` kan tool-, bestands- en
URL-toestemmingen breed automatisch goedkeuren. Gebruik dit niet standaard:
beoordeel verzoeken zelf, zeker op een gedeelde machine. Zet het alleen
bewust aan in een geïsoleerde omgeving nadat je de gevolgen begrijpt.

**Controlepunt:** het roster, de charters, teamafspraken en GPT-modelvoorkeuren
zijn nagekeken en opgeslagen. Er is nog geen To-Do-appcode.

### Commitcheckpoint: Squad-team aanmaken

Bekijk de nieuwe en gewijzigde roster-, charter-, model- en routingbestanden
in de staged diff. Commit alleen nadat je de inhoud hebt gecontroleerd:

```bash
git status --short
git add .squad
git diff --cached --stat
git diff --cached -- .squad
git commit -m "Add initial Squad team"
```

---

# Fase 3 · Specificeren, bouwen en draaien

## Stap 5: laat de architect de OpenSpec-change voorstellen

Lees zelf eerst de [productopdracht](../workshop/opdracht.md). Vraag daarna
de coordinator:

```text
Laat de architect met de OpenSpec-skill openspec-propose de change
build-todo maken op basis van workshop/opdracht.md. Maak proposal.md,
design.md, specs/ en tasks.md. Vertaal alle producteisen naar concrete,
toetsbare scenario's, waaronder trimmen, lege invoer, dubbele titels,
onafhankelijke acties, refresh, SSR, toegankelijkheid en opslagfouten.

Stel bij onduidelijkheid vragen in plaats van gedrag te verzinnen. Specificeer
hoe onleesbare opslag veilig wordt afgehandeld zonder data stilzwijgend te
overschrijven. Bestaande menuopties uit de TanStack-boilerplate die niet
relevant zijn voor de To-Do-app mogen worden verwijderd. Gebruik
shadcn/ui-componenten en Tailwind CSS voor de UI en pas het Ocean
thema toe. Houd de implementatie POC-klein: voeg geen producteisen
of productie-infrastructuur toe. Verdeel het werk over frontend, domein en
tester. De tester doet alleen een korte smoketest van de happy path; maak
geen uitgebreide teststrategie of coverage-doel. Maak nog geen appcode. Toon
alle artefacten voor mijn review en wacht op mijn goedkeuring.
```

Bekijk samen `openspec/changes/build-todo/`. De proposal legt reden en scope
vast; de specs beschrijven gedrag en scenario's; het design beschrijft de
technische aanpak; tasks maken het werk uitvoerbaar. De productbrief is geen
goedgekeurde specificatie. Beslis expliciet over fout- en herstelgedrag.

**Terminal:**

```bash
openspec status --change build-todo
openspec validate build-todo --strict
git status --short
git add openspec/changes/build-todo
git diff --cached --stat
git diff --cached -- openspec/changes/build-todo
```

Stage de change voordat je de diff bekijkt, zodat ook nieuw gegenereerde
bestanden zichtbaar zijn. Beoordeel deze staged diff in stap 6; commit nog
niet.

**Wat dit doet:** de architect zet de productintentie om in reviewbare
OpenSpec-artefacten. De validatie controleert structuur, niet of de inhoud
volledig of juist is.

**Controlepunt:** de change valideert, de eisen en openstaande beslissingen
zijn zichtbaar en de architect heeft gewacht op jouw review.

## Stap 6: handmatige review en goedkeuring door de workshopvolger

Dit is een handmatige controle door jou als reviewer/workshopvolger, geen
agenttaak of automatische gate. Lees de proposal, het ontwerp, alle
specificaties en `tasks.md`. Controleer zelf:

- beantwoorden de scenario's alle producteisen uit de opdracht?
- zijn scope en fout-/herstelgedrag duidelijk en is niets erbij verzonnen?
- zijn ontwerp en taken in lijn met de specificatie?
- is er nog een productbeslissing die jij moet nemen?

Vraag bij onduidelijkheden om aanpassing. Voer daarna opnieuw
`openspec validate build-todo --strict` uit en review de aangepaste change
opnieuw. Als reviewer geef je pas expliciet goedkeuring als je tevreden bent;
agents mogen niet namens jou goedkeuren.


**Controlepunt:** jij hebt de change handmatig goedgekeurd en meldt dat
expliciet in de Copilot-sessie. Er is nog geen implementatie gestart.

### Commitcheckpoint: goedgekeurde OpenSpec-change

Na je expliciete goedkeuring, werk de staged diff bij en controleer die nog
een keer. Commit alleen de goedgekeurde change:

```bash
git add openspec/changes/build-todo
git diff --cached --stat
git diff --cached -- openspec/changes/build-todo
git commit -m "Add reviewed To-Do OpenSpec change"
```

## Stap 7: maak de TanStack Start-starter en activeer Intent

In deze stap zetten we eerst de boilerplate neer: een werkende, officiële
TanStack Start-basis met de projectstructuur en frameworkconfiguratie waarop
de app gebouwd kan worden. Zo besteden agents hun tijd aan de To-Do-use-case
in plaats van zelf de basisinrichting te bedenken. De starter is alleen het
fundament; hij bevat nog geen To-Do-functionaliteit en vervangt de
goedgekeurde OpenSpec-change niet.

Sluit Copilot af of gebruik een tweede terminal. Maak de starter in de vaste
map `todo-app`:

```bash
pnpm dlx gitpick TanStack/router/tree/main/examples/react/start-basic todo-app
cd todo-app
pnpm install
pnpm dev
```

Open de getoonde URL, controleer de starter en stop de server met Ctrl+C.
De starter bevat nog niet de To-Do-functionaliteit. Bewaar
`todo-app/pnpm-lock.yaml`. Als pnpm dependency-buildscripts blokkeert,
beoordeel die met `pnpm approve-builds` en keur alleen vertrouwde scripts
goed.

Installeer TanStack Intent in `todo-app`:

```bash
pnpm add -D @tanstack/intent
pnpm exec intent install
```

Kies in de interactieve installer **Enable all**. Daarmee worden de
Intent-skills voor de herkende packages beschikbaar gemaakt in deze
repository.

### Wat is TanStack Intent?

TanStack Intent is een systeem voor versiegebonden agentinstructies en
skills. Het maakt TanStack-kennis die bij packages in het lockfile hoort
vindbaar voor coding agents. Een skill kan concrete richtlijnen geven voor
API-gebruik, projectconventies, installatie en veelvoorkomende valkuilen.
Intent schrijft zelf geen To-Do-functionaliteit en garandeert niet dat een
agent de instructies correct toepast.

### Bekijk en laad alleen relevante skills

Bekijk daarna welke skills jouw installatie aanbiedt:

```bash
pnpm exec intent list
```

Controleer dat `todo-app/AGENTS.md` de door Intent gegenereerde
instructieblokken bevat. Als Intent een ander instructiebestand heeft
bijgewerkt, wijs de agents daarop. **Enable all** maakt skills beschikbaar;
het laadt ze niet allemaal tegelijk.

Voor deze use-case zijn vooral skills relevant die betrekking hebben op
TanStack Start en Router, route-opbouw, SSR en de grens tussen server en
browser. Dat is belangrijk omdat de app `localStorage` gebruikt, dat alleen
in de browser beschikbaar is. React UI- en toegankelijkheidsrichtlijnen zijn
ook relevant. Skills voor ongebruikte onderdelen zoals database,
authenticatie, TanStack Query of tabellen hoef je voor deze change niet te
laden.

Laat agents vanuit `todo-app/` eerst `pnpm exec intent list` uitvoeren en
vervolgens alleen de meest relevante beschikbare skill laden:

```bash
pnpm exec intent load <package>#<skill>
```

Kies package- en skillnamen uit de uitvoer van `intent list`; die verschillen
per geïnstalleerde versie. Verzin geen namen.

**Wat dit doet:** de boilerplate voorkomt handmatige basisconfiguratie.
Intent maakt de standaard TanStack-skills beschikbaar; de agents laden
vervolgens alleen de richtlijnen die bij hun taak en de geïnstalleerde
packageversies passen. Skills ondersteunen de OpenSpec, maar vervangen die
of de menselijke review niet. De starter en skilllijst kunnen veranderen;
het lockfile legt de geïnstalleerde packageversies vast.

**Controlepunt:** de starter start, Intent toont beschikbare skills en het
lockfile staat in `todo-app/`.

### Commitcheckpoint: TanStack-starter en Intent

Stage de starter, het lockfile en de Intent-configuratie voordat je de diff
bekijkt. Zo zijn ook de nieuw aangemaakte bestanden zichtbaar:

```bash
git status --short
git add todo-app
git diff --cached --stat
git diff --cached -- todo-app
git commit -m "Add TanStack starter and Intent setup"
```

## Stap 8: implementeer de goedgekeurde change met Squad

Ga terug naar de repositoryroot en start Squad opnieuw:

```bash
copilot --agent squad
```

Vraag de coordinator:

```text
Lees `.squad/decisions.md`, de goedgekeurde OpenSpec-change `build-todo` en de
Intent-instructies die tijdens stap 7 in `todo-app/` zijn aangemaakt. Lees ook
de `tasks.md` van de change. Controleer bij de workshopvolger/reviewer dat
deze exacte versie handmatig is goedgekeurd. Ontbreekt die goedkeuring of is
de change daarna gewijzigd, stop dan en vraag om een nieuwe review. Keur
nooit zelf goed.

Laat de architect het werk verdelen volgens de goedgekeurde `tasks.md`.
Frontend- en domein-engineers voeren alleen die taken uit; stem interfaces af
voordat agents parallel aan overlappende bestanden werken. Behoud alle
producteisen, maar kies de kleinste passende POC-implementatie en voeg geen
extra scope of productie-infrastructuur toe.

Iedere TanStack-agent voert vanuit `todo-app/` `pnpm exec intent list` uit
en laadt alleen de meest relevante beschikbare skill met
`pnpm exec intent load <package>#<skill>`. Verzin geen skillnamen. Meld de
geladen skill en het werkelijk gebruikte GPT-model; rapporteer iedere
fallback.

De tester voert alleen één korte happy-path-smoketest uit. Start geen brede
edge-case-, regressie- of coverage-suite. Rapporteer welke goedgekeurde
producteisen niet zijn getest of geverifieerd; claim niet dat die bewezen
voldoen. Stop en vraag om een OpenSpec-wijziging en nieuwe handmatige
goedkeuring als er een productbeslissing nodig is. Toon de resultaten, open
punten en gebruikte modellen; archiveer de change nog niet.
```

Gebruik `/tasks` om lopend parallel werk te volgen. Parallelle uitvoering
bespaart tijd, maar is geen garantie dat agents geen bestanden tegelijk
wijzigen. De architect bewaakt interfaces en beoordeelt het geïntegreerde
resultaat. Als een scenario ontbreekt of er een nieuwe productbeslissing
nodig is, stop dan en wijzig eerst de OpenSpec-change.

## Stap 9: start de app en voer de happy-path-smoketest uit

Vraag hoe je de app start en volg de scripts uit `todo-app/`:

```text
Hoe start ik de To-Do-app en welke build- en typecheckcommando's zijn
beschikbaar? Start de app, voer de kortste relevante build- en typecheck uit
als die zijn ingericht, en rapporteer ontbrekende controles. Voer alleen de
afgesproken snelle happy-path-smoketest uit; start geen brede test- of
coverage-suite.
```

Open de app in een browser en doorloop één keer de hoofdroute: voeg een taak
toe, controleer dat die in de lijst staat, rond die af, heropen die, refresh
de pagina en verwijder de taak. Test geen randgevallen als onderdeel van
deze smoketest. Noteer afzonderlijk welke andere goedgekeurde producteisen
niet zijn getest.

**Controlepunt:** de app start en de hoofdroute werkt end-to-end. De
smoketest is geslaagd of de fout is gemeld; overige niet-geteste eisen en
open punten zijn expliciet benoemd.

---

# Fase 4 · Review en vervolg

## Stap 10: review het resultaat en archiveer de change

Vraag de architect om een onafhankelijke review:

```text
Review de implementatie tegen de goedgekeurde OpenSpec-change. Maak per eis
onderscheid tussen code die je hebt nagekeken, gedrag dat de happy-path-
smoketest heeft aangetoond en eisen die niet zijn geverifieerd. Voeg geen
productieharding of brede teststrategie toe. Toon de werkelijk gebruikte
modellen en fallbacks, Intent-skills, build- en typecheckresultaten en open
risico's. Verander geen specificatie of goedkeuring zonder mij.
```

Voer zelf de controles uit die bij de app zijn ingericht. Bekijk de uiteindelijke
wijzigingen en controleer in de repositoryroot:

```bash
openspec validate build-todo --strict
git status --short
git diff --stat
```

Na de geslaagde smoke test stage je alleen de bedoelde appbestanden. Stage
vóór je commit zodat de diff alle nieuwe en gewijzigde bestanden toont.
Controleer de volledige staged diff, niet alleen de bestandsnamen:

```bash
git status --short
git add todo-app
git diff --cached --stat
git diff --cached
git commit -m "Implement approved To-Do change"
```

Neem geen niet-gerelateerde logs of lokale instellingen mee. Controleer op
geheimen en onbedoelde wijzigingen vóór je commit. Archiveer daarna de afgeronde
change met de `openspec-archive-change`-skill en controleer de bijgewerkte
hoofd-specs en gearchiveerde change. Commit de archiveerwijzigingen apart:

```bash
git status --short
git add openspec/specs openspec/changes/archive
git diff --cached --stat
git diff --cached -- openspec
git commit -m "Archive completed To-Do change"
```

**Controlepunt:** de review is door jou geaccepteerd, bekende risico's zijn
zichtbaar en de change is pas gearchiveerd nadat app en OpenSpec-artefacten
samen zijn afgerond.

## Stap 11: voeg een Scrum Master toe aan het team

Breid nu het bestaande Squad-team uit met één nieuwe rol. Vraag Squad om een
voorstel:

```text
Voeg aan het bestaande team een rol voor een Scrum Master toe. Deze rol voert
op verzoek korte retrospectives uit. Laat de Scrum Master de beschikbare
GitHub Copilot- en Squad-logs van deze workshop analyseren en op basis daarvan
concrete verbeteringen voor de charters van teamleden voorstellen.

Laat de Scrum Master geen charters zelf aanpassen. Toon eerst de charter,
verantwoordelijkheden, grenzen, modelkeuze en voorgestelde wijzigingen aan
roster en routing. Gebruik alleen een GPT-model dat in mijn Copilot CLI
beschikbaar is; geef `gpt-6.3-astra` de voorkeur als het beschikbaar is en
meld een eventuele fallback. Wacht op mijn review en bevestiging voordat je
deze bestanden wijzigt. Wijzig geen To-Do-code of OpenSpec-producteisen.
```

Beoordeel het voorstel en bevestig het pas als de rol en grenzen duidelijk
zijn:

```text
Ziet er goed uit. Voeg de Scrum Master toe aan het team.
```

Bekijk daarna de wijzigingen. Afhankelijk van de Squad-versie worden onder
andere deze bestanden aangemaakt of bijgewerkt:

- `.squad/agents/<scrum-master>/charter.md` en `history.md`;
- `.squad/config.json` voor de modelvoorkeur van de nieuwe rol;
- `.squad/casting/registry.json` en `history.json`;
- `.squad/team.md` en `.squad/routing.md`;
- eventueel `.squad/decisions.md`.

Controleer dat het bestaande roster en de eerdere teamafspraken behouden
zijn. De registry houdt doorgaans het actieve roster bij; het history-bestand
legt castingwijzigingen vast.

### Commitcheckpoint: Scrum Master toevoegen

Stage de nieuwe rol en de bijbehorende roster- en routingwijzigingen. Stage
alleen paden die bij deze rol zijn gewijzigd; controleer de staged diff op
onbedoelde wijzigingen voordat je commit:

```bash
git status --short
git add .squad/agents .squad/casting .squad/config.json .squad/team.md .squad/routing.md .squad/decisions.md
git diff --cached --stat
git diff --cached -- .squad
git commit -m "Add Scrum Master to Squad"
```

Test de nieuwe rol met een korte opdracht:

```text
Scrum Master: voer een korte retrospectief uit over deze workshop-sessie.
Gebruik alleen de beschikbare Copilot- en Squad-logs. Stel één concrete
charterverbetering voor per actief teamlid, met een korte onderbouwing.
Wijzig geen charters; wacht op mijn review.
```

**Wat dit oefent:** Squad kan niet alleen werk uitvoeren, maar ook het eigen
samenwerkingsproces inspecteren en verbeteringen voorstellen. De deelnemer
blijft degene die charterwijzigingen beoordeelt en goedkeurt.

## Stap 12: oefen een vervolg feature

Heb je tijd over? Oefen dan hoe je een nieuwe functionaliteit toevoegt:
begin met een OpenSpec-change en doorloop daarna de review- en
implementatiestappen. Mogelijke voorbeelden:

- Voeg dark mode-ondersteuning toe aan de app.
- Voeg een nieuwe filteroptie toe aan de takenlijst.
- Voeg een sorteerfunctie toe aan de takenlijst.
- Voeg een nieuwe categorie toe voor taken (bijvoorbeeld werk of privé).
- Voeg een deadlinefunctionaliteit toe aan taken.

**Wat dit oefent:** nieuwe functionaliteit volgt dezelfde spec-first
werkwijze; de To-Do-use-case blijft leidend totdat de product owner scope
expliciet wijzigt.

Commit ook deze vervolgfeature pas na de handmatige review en smoke test.
Stage alleen de appbestanden die bij de feature horen en controleer de staged
diff, zodat eventuele nieuwe bestanden zichtbaar zijn:

```bash
git status --short
git add todo-app
git diff --cached --stat
git diff --cached -- todo-app
git commit -m "Add reviewed To-Do feature"
```

## Bronnen

- [Squad: installatie en modelkeuze](https://github.github.com/squad/docs/features/model-selection/)
- [OpenSpec: CLI en ondersteunde tools](https://openspec.dev/docs/cli)
- [TanStack Start: aan de slag](https://tanstack.com/start/latest/docs/framework/react/getting-started)
- [TanStack Intent: quick start](https://tanstack.com/intent/latest/docs/getting-started/quick-start-consumers)
