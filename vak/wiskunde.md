---
layout: page
title: "AI in de wiskundeles: leidraad voor leerkrachten (proefversie)"
description: >-
  Negen leidraden om AI in de wiskundeles zo in te zetten dat leerlingen er meer door
  leren, met het onderzoek erachter en de principes uit Robot-Proof van Vivienne Ming.
permalink: /vak/wiskunde/
---

Wiskunde is het vak waarover we op deze site het meeste en het stevigste onderzoek
verzamelden. Het is ook het vak waar een chatbot het snelst het werk overneemt. Deze
leidraad vertaalt onze
[tien uitgangspunten]({{ '/vak/' | relative_url }}) naar de wiskundeles, met extra
aandacht voor de principes uit
[Robot-Proof]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %}) van
Vivienne Ming.

*Proefversie van 30 november 2026, bedoeld voor leerkrachten wiskunde in het secundair
onderwijs. Bij elke leidraad staat wat uit **onderzoek** komt, wat een principe uit
**Robot-Proof** is en wat onze eigen vertaling **in de les** is. Die vertaling is niet in
een klas getest.*

## In het kort

- Laat leerlingen basisvaardigheden zonder AI inoefenen en toets zonder AI.
- Vraag altijd eerst een eigen poging. AI komt daarna, als tegenspreker of hintgever.
- Kies een tutor die hints geeft en vragen stelt, geen gewone chatbot.
- Reken er niet op dat leerlingen een tutor vanzelf goed gebruiken. Organiseer het.
- Geef geregeld een slecht gesteld probleem en beoordeel ook vragen en fouten.

## Waarom wiskunde een bijzonder geval is

Dit is onze eigen redenering. Een klassieke wiskundeoefening is wat Vivienne Ming een
goed gesteld probleem noemt: de methode is bekend en het antwoord kun je nakijken. Net
daar zijn machines volgens haar sterk in. Dat heeft twee gevolgen.

- **Het risico is groter.** Een leerling die een oefening aan een chatbot geeft, krijgt
  meteen een uitgewerkte oplossing. Het oefenen zelf, waar het om draait, valt dan weg.
  Het onderzoek hieronder bevestigt dat voor wiskunde.
- **De kans is ook groter.** Als de machine de standaardoefening oplost, komt er ruimte
  voor wat volgens Ming meer waarde krijgt: zelf een vraag scherpstellen, aannames kiezen,
  een aanpak verdedigen en een redenering van iemand anders nakijken.

## Wat zegt het onderzoek over AI en wiskunde?

| Studie | Wie en wat | Wat we eruit meenemen |
|---|---|---|
| [PNAS-studie]({{ site.baseurl }}{% post_url 2026-08-22-pnas-ai-zonder-vangrails %}) | Gerandomiseerde studie bij middelbare scholieren wiskunde | Een gewone chatbot verbeterde de oefenprestaties, maar schaadde het leren zodra de AI wegviel. Een tutor met didactische vangrails vermeed die schade grotendeels. |
| [Khanmigo]({{ site.baseurl }}{% post_url 2026-08-30-nber-khanmigo-tweejarig-experiment %}) | Tweejarig gerandomiseerd experiment in 18 Amerikaanse middenscholen, werkpaper | De AI-tutor hielp amper meer dan gewoon oefenen. De mediaanleerling stuurde maar op een derde van de oefendagen een bericht, en in amper 17 procent van de sessies met een fout. |
| [Metacognitieve feedback]({{ site.baseurl }}{% post_url 2026-09-20-arxiv-metacognitieve-feedback-cognitief-uitbesteden %}) | Vooraf geregistreerd experiment met 704 volwassenen die breuken oefenden, preprint | Een kort bericht over het gevolg van "geef me de oplossing" verminderde het opvragen van antwoorden en verbeterde de test zonder hulp. Punten belonen had geen aantoonbaar effect. |
| [Math with Matt]({{ site.baseurl }}{% post_url 2026-09-06-arxiv-math-with-matt-emotionele-steun-wiskunde %}) | Klasstudie algebra in het zevende leerjaar, preprint | Een tutor met emotionele steun leverde geen grotere leerwinst op, wel hetzelfde niveau in minder tijd en met minder hints. |
| [Sneller klaar, minder geleerd]({{ site.baseurl }}{% post_url 2026-08-22-arxiv-sneller-klaar-minder-geleerd %}) | Studenten hoger onderwijs, preprint | De studietijd op wiskundeproblemen waar AI goed in is, daalde cumulatief met 26,9 procent over elf kwartalen. |
| [14.637 chatbotantwoorden]({{ site.baseurl }}{% post_url 2026-08-30-arxiv-llm-tutor-scaffolding %}) | Universitair vak over AI (geen wiskunde), preprint | Meer dan 95 procent van de antwoorden van een LLM-tutor was uitleggen of oplossen. |

Geen van deze studies komt uit een Vlaamse klas. Wat ze gemeen hebben, is dat het
ontwerp van de tool en de manier van gebruiken zwaarder wegen dan de vraag of er AI
gebruikt wordt.

## Negen leidraden voor de wiskundeles

### 1. Oefen basisvaardigheden zonder AI in, en toets zonder AI

- **Onderzoek.** In de PNAS-studie deden leerlingen met een gewone chatbot het beter
  tijdens het oefenen, maar slechter zodra de AI wegviel. De studie over studietijd
  waarschuwt dat sneller klaar zijn ook betekent dat er minder kennis wordt opgebouwd.
- **Robot-Proof.** Volgens Ming moet het begrip van de mens komen. In haar experiment
  deden studenten die het antwoord van het model overnamen het niet beter dan het model
  alleen.
- **In de les.** Houd de eerste oefenreeks van een nieuw onderwerp AI-vrij, in de klas en
  op papier. Leg aan leerlingen uit waarom: je oefent om het zelf te kunnen, niet om de
  oefening af te hebben. Toets wat leerlingen zonder AI kunnen.

### 2. Vraag eerst een eigen poging

- **Robot-Proof.** Bij Ming schrijft een leerling altijd eerst zelf een versie. AI geeft
  nooit het eindantwoord.
- **Onderzoek.** In een
  [experiment met universiteitsstudenten]({{ site.baseurl }}{% post_url 2026-08-22-arxiv-leereffect-generatieve-ai %})
  behielden studenten die AI om uitleg vroegen meer leerwinst dan studenten die AI het
  werk lieten maken. Dat was geen wiskundestudie en het is een preprint.
- **In de les.** Spreek een vaste regel af: wie AI wil gebruiken, toont eerst zijn eigen
  aanpak, ook als die vastloopt. Een halve oplossing met een duidelijke vraag ("ik weet
  niet hoe ik van stap 2 naar stap 3 ga") is een goed vertrekpunt.

### 3. Kies een tutor die hints geeft, geen antwoordenmachine

- **Onderzoek.** De PNAS-studie en het
  [overzicht van de Europese Commissie]({{ site.baseurl }}{% post_url 2026-09-27-ec-friend-or-foe-generatieve-ai-leren %})
  wijzen in dezelfde richting: educatieve tools met vangrails doen het beter dan algemene
  chatbots. Een standaardtutor legt volgens de analyse van 14.637 antwoorden vooral uit en
  lost op. De studie met Math with Matt nuanceert de verwachtingen: een warmere tutor
  maakte leerlingen niet beter in algebra, wel efficiënter.
- **Robot-Proof.** Ming noemt dit *productive friction*. Haar model "Socrates" gaf nooit
  een antwoord en stelde alleen vragen. Studenten vonden het vervelend, maar werkten er
  beter door samen met het model.
- **In de les.** Gebruik waar mogelijk een tool die ontworpen is om te begeleiden. Een
  voorbeeld dat we bespraken is
  [Khanmigo]({{ site.baseurl }}{% post_url 2026-11-29-khanmigo-ai-tutor-en-lesassistent %}),
  al is de leerlingentutor daarvan voorlopig alleen in de Verenigde Staten te koop.
  Werk je toch met een algemene chatbot, geef die dan vooraf een instructie mee. Een
  voorbeeld van ons, dat niet in een klas getest is:

> Je bent een wiskundetutor voor een leerling van het secundair onderwijs. Geef nooit de
> oplossing of een volledig uitgewerkte stap. Vraag eerst wat de leerling al geprobeerd
> heeft. Geef daarna één hint of stel één vraag per beurt. Als de leerling om het antwoord
> vraagt, zeg dan dat hij meer leert door de stap zelf te zetten, en geef een kleinere
> hint.

Ga na of de tool die je kiest past binnen de afspraken van je school over leeftijd en
privacy.

### 4. Maak hulp vragen zichtbaar

- **Onderzoek.** In het experiment met breuken kregen deelnemers hulp in drie treden:
  een hint, een tussenstap of de volledige oplossing. Een kort bericht dat het gevolg van
  meteen de oplossing vragen benoemde, deed deelnemers duidelijk minder vaak het volledige
  antwoord opvragen (odds ratio 0,47) en verbeterde hun score zonder hulp (odds ratio
  1,51). De AI-assistent zelf verlaagde de testscore niet tegenover de groep zonder AI.
- **In de les.** Werk met een hinttrap: eerst een hint, dan een tussenstap, en de
  oplossing pas als laatste redmiddel. Laat leerlingen bijhouden welke trede ze nodig
  hadden. Zeg het hardop als iemand meteen naar de oplossing grijpt: "dan lees je de
  stappen in plaats van ze te oefenen". Geef geen punten voor weinig hulp vragen, want
  dat werkte in het experiment niet.

### 5. Plan en begeleid het gebruik

- **Onderzoek.** In het experiment met Khanmigo probeerde 96 procent van de leerlingen de
  tutor minstens één keer, maar ze gebruikten hem daarna nauwelijks. De berichten die ze
  wel stuurden waren meestal kale antwoorden of klikken op voorgestelde vragen, geen
  wiskundig gesprek. De leerwinst was vergelijkbaar met oefenen zonder AI-hulp.
- **In de les.** Doe klassikaal voor hoe een goed gesprek met een tutor verloopt: wat je
  al probeerde, waar je vastloopt, welke hint je vraagt. Bespreek daarna samen een paar
  gesprekken van leerlingen. Verwacht niet dat een tutor de begeleiding van de leerkracht
  vervangt.

### 6. Laat AI de redenering aanvallen, en laat leerlingen AI nakijken

- **Robot-Proof.** Met de *Nemesis prompt* vraag je AI om je eigen werk als strenge
  criticus aan te vallen. Daarna beslis je zelf welke kritiek terecht is. Voor kinderen
  noemt Ming dat de rol van "Chief AI Critic": AI is een feilbare medewerker die je
  bevraagt, geen autoriteit.
- **In de les.** Twee werkvormen, allebei van ons:
  - *De criticus.* Een leerling werkt een bewijs, een modelleringsopdracht of een
    vraagstuk zelf uit en vraagt AI daarna om elke zwakke plek aan te wijzen. De leerling
    noteert welke opmerkingen kloppen en welke niet, en waarom.
  - *De nakijker.* Geef de klas een door AI uitgewerkte oplossing en laat leerlingen
    zoeken of ze klopt, waar de redenering onduidelijk is en hoe het korter of eleganter
    kan. Kies de oplossing zelf uit, zodat je weet wat er te vinden valt.

### 7. Geef geregeld een slecht gesteld probleem

- **Robot-Proof.** Dit is het kernidee van het boek: de waarde van mensen verschuift naar
  problemen waarbij ook de vraag nog niet vastligt.
- **In de les.** Enkele voorbeelden van ons. Ze volgen geen leerplan en zijn bedoeld als
  inspiratie.
  - *Schatten en meten.* "Hoeveel water verbruikt onze school in een week?" Welke
    gegevens heb je nodig, en hoe kom je eraan?
  - *Functies en vergelijken.* "Welk abonnement is het voordeligst?" Dat hangt af van
    aannames over het gebruik, die leerlingen zelf moeten kiezen en verdedigen.
  - *Statistiek.* "Klopt deze krantenkop?" bij een dataset of grafiek, zonder dat de
    methode gegeven is.
  - *Meetkunde.* "Is de speelplaats groot genoeg?" Leerlingen moeten eerst bepalen wat
    "groot genoeg" betekent.

  Laat leerlingen eerst zelf de vraag scherpstellen en hun aannames opschrijven. AI komt
  pas daarna, als criticus (leidraad 6). Beoordeel de vraagstelling en de aannames mee,
  niet alleen de uitkomst.

### 8. Beoordeel ook vragen en fouten

- **Robot-Proof.** Ming raadt leerkrachten aan om minder uitsluitend juiste antwoorden op
  goed gestelde problemen te beoordelen, goede vragen te belonen en productief falen aan
  te moedigen. In een eigen studie zag ze dat de meeste studenten bang waren om publiek
  fout te zijn, ook zonder straf.
- **Onderzoek.** In de studie met Math with Matt daalde de wiskundeangst in beide
  versies van de tutor.
- **In de les.** Vertaal Mings *Failure Resume* naar een foutenlogboek: leerlingen
  noteren af en toe een fout die hen iets leerde. Geef bij een open opdracht een deel van
  de punten voor de kwaliteit van de vragen die een leerling stelde. Laat leerlingen een
  oplossing mondeling toelichten, zodat begrip en niet alleen de uitkomst telt.

### 9. Gebruik AI voor je eigen voorbereiding, en kijk alles na

- **Praktijk.** De
  [Mathelo Prompt builder]({{ site.baseurl }}{% post_url 2026-11-27-klascement-mathelo-prompt-builder-wiskunde-eerste-graad %})
  helpt wiskundeleerkrachten in de eerste graad om prompts te maken die aansluiten op de
  leerplannen van de A-stroom en B-stroom. De lerarentools van Khanmigo zijn gratis en
  ondersteunen Nederlands, al is die taal volgens Khan Academy niet volledig getest.
- **In de les.** AI voor de leerkracht is iets anders dan AI voor de leerling: jij hebt
  de vakkennis om de output te beoordelen. Reken elke gegenereerde oefening en oplossing
  zelf na voor je ze gebruikt.

## Wanneer zonder AI, wanneer met?

Dit overzicht is onze eigen vertaling van de leidraden hierboven.

| Lesfase | Zonder AI | Met AI, onder voorwaarden |
|---|---|---|
| Nieuwe leerstof begrijpen | Uitleg en eerste voorbeelden door de leerkracht | Na een eigen poging een andere uitleg vragen |
| Inoefenen | De eerste oefenreeks, in de klas en op papier | Verdere oefeningen met een tutor die hints geeft, met hinttrap |
| Probleemoplossen en modelleren | De vraag scherpstellen en een eigen aanpak kiezen | AI als criticus van de eigen oplossing |
| Toetsen | Altijd | Niet |
| Lesvoorbereiding door de leerkracht | Nakijken van alles wat AI maakte | Oefeningen, varianten en differentiatie laten voorstellen |

## Wat we nog niet weten

- **Geen Vlaams klasonderzoek.** De studies komen vooral uit de Verenigde Staten en
  deels uit het hoger onderwijs. Verschillende zijn preprints of werkpapers.
- **Mings experiment ging niet over wiskunde.** Studenten deden voorspellingen over de
  toekomst. Het is een pilootstudie zonder peer review, en de cijfers verschillen per
  interview. Meer daarover in onze
  [bespreking van het boek]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %}).
- **Slecht gestelde problemen zijn een stelling, geen bewezen aanpak.** We vonden geen
  onderzoek dat toont dat zulke opdrachten in de wiskundeles tot betere resultaten leiden.
- **De langetermijneffecten zijn onbekend.** De Europese Commissie vraagt daarom zelf om
  langlopend onderzoek.
- **Onze voorbeelden zijn niet getest.** De tutorinstructie, de werkvormen en de
  voorbeeldproblemen zijn voorstellen. Laat ons weten wat in jouw klas werkt, via de
  [Over-pagina]({{ '/over/' | relative_url }}).

## Bronnen

De oorspronkelijke publicaties staan telkens onderaan de artikels waarnaar we linken.

- Boek: [Robot-Proof (Vivienne Ming)]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %}), met alle bronnen over het boek en het experiment
- [PNAS-studie: generatieve AI zonder vangrails kan het leren schaden]({{ site.baseurl }}{% post_url 2026-08-22-pnas-ai-zonder-vangrails %})
- [Tweejarig experiment met Khanmigo]({{ site.baseurl }}{% post_url 2026-08-30-nber-khanmigo-tweejarig-experiment %})
- [Metacognitieve feedback tegen het uitbesteden van denkwerk]({{ site.baseurl }}{% post_url 2026-09-20-arxiv-metacognitieve-feedback-cognitief-uitbesteden %})
- [Klasstudie met Math with Matt]({{ site.baseurl }}{% post_url 2026-09-06-arxiv-math-with-matt-emotionele-steun-wiskunde %})
- [Sneller klaar, minder geleerd]({{ site.baseurl }}{% post_url 2026-08-22-arxiv-sneller-klaar-minder-geleerd %})
- [Studie van 14.637 chatbotantwoorden]({{ site.baseurl }}{% post_url 2026-08-30-arxiv-llm-tutor-scaffolding %})
- [AI-toegang verhoogt testscores, vooral bij wie AI om uitleg vraagt]({{ site.baseurl }}{% post_url 2026-08-22-arxiv-leereffect-generatieve-ai %})
- [Europese Commissie: betere prestaties betekenen nog niet beter leren]({{ site.baseurl }}{% post_url 2026-09-27-ec-friend-or-foe-generatieve-ai-leren %})
- [Khanmigo: de AI-tutor en lesassistent van Khan Academy]({{ site.baseurl }}{% post_url 2026-11-29-khanmigo-ai-tutor-en-lesassistent %})
- [AI prompt builder voor wiskunde voor de eerste graad]({{ site.baseurl }}{% post_url 2026-11-27-klascement-mathelo-prompt-builder-wiskunde-eerste-graad %})
- Meer horen: Vivienne Ming was op 25 juli 2026 te gast in de wiskundepodcast [Breaking Math](https://rss.com/podcasts/breaking-math/3020662/) (Engelstalig), onder meer over AI-tutoren die gewoon antwoorden geven
