---
layout: page
title: "AI in de les fysica: leidraad voor leerkrachten (proefversie)"
description: >-
  Acht leidraden om AI in de les fysica zo in te zetten dat leerlingen er meer door
  leren, met het onderzoek erachter en de principes uit Robot-Proof van Vivienne Ming.
permalink: /vak/fysica/
---

Een chatbot lost een klassiek vraagstuk uit de mechanica in enkele seconden op, in
vlotte zinnen en met de formules erbij. Of het antwoord klopt, is een andere zaak, en
wie het overneemt heeft zelf niet geredeneerd. Deze leidraad vertaalt onze
[tien uitgangspunten]({{ '/vak/' | relative_url }}) naar de les fysica, met extra
aandacht voor de principes uit
[Robot-Proof]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %}) van
Vivienne Ming.

*Proefversie van 2 januari 2027, bedoeld voor leerkrachten fysica en
natuurwetenschappen in het secundair onderwijs. Bij elke leidraad staat wat uit
**onderzoek** komt, wat een principe uit **Robot-Proof** is en wat onze eigen vertaling
**in de les** is. Die vertaling is niet in een klas getest.*

## In het kort

- Laat leerlingen eerst zelf voorspellen en redeneren. AI komt daarna.
- Behandel een AI-antwoord als een bewering die je toetst: eenheden, grootteorde,
  grensgevallen, en waar het kan een meting.
- Kies een tutor die stap voor stap begeleidt. Het bekendste positieve resultaat in
  fysica komt van een zorgvuldig ontworpen tutor, niet van een gewone chatbot.
- Houd meten, grafieken lezen en het practicum bij de leerling.
- Geef geregeld een slecht gesteld probleem en beoordeel ook de redenering.

## Waarom fysica een bijzonder geval is

Dit is onze eigen redenering. Fysica vraagt twee dingen tegelijk: rekenen met formules
en een beeld hebben van wat er gebeurt. Het rekenwerk is vaak wat Vivienne Ming een goed
gesteld probleem noemt. Het beeld vormen, een model kiezen en beslissen wat je mag
verwaarlozen, is dat niet.

{% include vak/fysica/gesteld.html %}

- **Een vlot antwoord is nog geen juist antwoord.** Een uitleg kan overtuigend klinken
  en fysisch fout zijn. Het onderzoek hieronder toont dat studenten dat verschil slecht
  zien als ze het onderwerp zelf niet beheersen.
- **De natuur is de scheidsrechter.** In fysica kun je een bewering toetsen met een
  meting of een proef. Dat maakt het een geschikt vak om leerlingen te leren dat je een
  AI-antwoord kunt en moet controleren.

## Wat zegt het onderzoek over AI en fysica?

{% include vak/fysica/kerncijfers.html %}

| Studie | Wie en wat | Wat we eruit meenemen |
|---|---|---|
| [AI-tutor aan Harvard](https://doi.org/10.1038/s41598-025-97652-6) | Gerandomiseerde studie met 194 studenten in een inleidend vak fysica, hoger onderwijs | Met een zorgvuldig ontworpen AI-tutor leerden studenten meer dan in een les actief leren, in minder tijd. De tutor begeleidde stap voor stap en steunde op vooraf geschreven oplossingen. Een effect op lange termijn is niet gemeten. |
| [Hoe beoordelen fysicastudenten AI-antwoorden?](https://doi.org/10.1103/PhysRevPhysEducRes.19.010142) | 102 eerste- en tweedejaarsstudenten fysica, studie van de Universiteit van Göttingen | Alle antwoorden van ChatGPT in de studie waren fout, onnauwkeurig, onvolledig of misleidend. Studenten zagen weinig verschil in taalkwaliteit met een modeloplossing. Bij het onderwerp dat ze het minst kenden, vonden ze een antwoord van ChatGPT even goed als de modeloplossing. |
| [Kritiekloos aanvaarden](https://arxiv.org/abs/2309.03087) | 39 studenten met een fysica-achtergrond, één groep met ChatGPT en één met een zoekmachine, congresbijdrage | Bijna de helft van de oplossingen die met ChatGPT tot stand kwamen, hielden studenten ten onrechte voor juist. Wie ChatGPT gebruikte, plakte vaak gewoon de opgave in het venster. |
| [Grafieken lezen](https://doi.org/10.1103/PhysRevPhysEducRes.20.010109) | ChatGPT-4 op een bekende toets over grafieken in de kinematica | Het model scoorde gemiddeld zoals leerlingen in een fysicacursus op het niveau van het secundair. Het stelde goede strategieën voor, maar had moeite om de grafieken zelf juist af te lezen. |
| [Onderzoekstaken met ChatGPT](https://arxiv.org/abs/2505.01106) | 63 leerlingen van 14 en 15 jaar, onderzoekstaken wetenschappen, preprint | Leerlingen merkten vage uitleg vaak niet op en stopten vroeg met doorvragen. Wie positiever stond tegenover AI, voerde een zwakker gesprek met de chatbot. |
| [Kritisch denken met ChatGPT](https://doi.org/10.30935/cedtech/13176) | Pilootstudie met 53 leerlingen secundair onderwijs | Twee eenvoudige activiteiten waarbij leerlingen antwoorden van ChatGPT beoordelen. De studie mat vooral hoe leerlingen over ChatGPT dachten, niet wat ze bijleerden. |
| [PISA 2025]({{ site.baseurl }}{% post_url 2026-09-13-oecd-pisa-2025-ai-gebruik-wetenschappen %}) | Meer dan 760.000 vijftienjarigen, toets wetenschappen | Wie AI schooltaken laat overnemen, scoort gemiddeld ongeveer 20 punten lager. Wekelijks gebruik "om te leren" hangt niet samen met lagere scores. Het gaat om een samenhang. |
{: .tabel-stapel}

Geen van deze studies komt uit een Vlaamse klas, en de meeste komen uit het hoger
onderwijs. De studies over fouten van ChatGPT dateren van 2023 en 2024. Nieuwere
modellen doen het op zulke vragen doorgaans beter: in een
[vervolgstudie](https://doi.org/10.3389/feduc.2024.1452414) uit 2024 scoorde het toen
nieuwste model van OpenAI het best van acht chatbots op de toets over grafieken. Wat
blijft, is de vaststelling dat leerlingen en studenten een antwoord slecht beoordelen
als ze de leerstof zelf niet beheersen.

## Acht leidraden voor de les fysica

### 1. Laat leerlingen eerst zelf voorspellen en redeneren {#l1}

- **Robot-Proof**{: .lbl .lbl-robotproof} Bij Ming maakt een leerling altijd eerst zelf een versie. AI geeft
  nooit het eindantwoord.
- **Onderzoek**{: .lbl .lbl-onderzoek} In de studie met 39 studenten was 42 procent van de vragen aan
  ChatGPT de opgave zelf, gekopieerd en geplakt. Bij een zoekmachine was dat 4 procent.
  De onderzoekers lezen dat als een teken dat er weinig werd nagedacht over de taak.
  De
  [PNAS-studie]({{ site.baseurl }}{% post_url 2026-08-22-pnas-ai-zonder-vangrails %})
  toonde voor wiskunde dat oefenen met een gewone chatbot het leren schaadt zodra de AI
  wegvalt.
- **In de les**{: .lbl .lbl-les} Laat leerlingen voor een proef, een simulatie of een vraagstuk hun
  voorspelling en hun redenering opschrijven: wat verwacht ik, en waarom? Wie AI wil
  gebruiken, toont eerst die eigen poging, ook als ze vastloopt.

### 2. Behandel een AI-antwoord als een bewering die je toetst {#l2}

- **Onderzoek**{: .lbl .lbl-onderzoek} In de studie uit Göttingen zagen fysicastudenten weinig verschil in
  taalkwaliteit tussen foute antwoorden van ChatGPT en een modeloplossing. Hoe beter ze
  het onderwerp naar eigen inschatting kenden, hoe beter ze het verschil in juistheid
  zagen. In de studie met 39
  studenten werd bijna de helft van de oplossingen met ChatGPT ten onrechte als juist
  aanvaard.
- **Robot-Proof**{: .lbl .lbl-robotproof} Ming noemt dit de rol van "Chief AI Critic": AI is een feilbare
  medewerker die je bevraagt, geen autoriteit.
- **In de les**{: .lbl .lbl-les} Geef leerlingen een vaste controlelijst voor elk antwoord, van AI of
  van henzelf: klopt de eenheid, is de grootteorde geloofwaardig, wat gebeurt er in een
  grensgeval, en welke wet is gebruikt? Toets waar het kan met een meting.

{% include vak/fysica/werkvormen.html %}

### 3. Kies een tutor die stap voor stap begeleidt {#l3}

- **Onderzoek**{: .lbl .lbl-onderzoek} In de studie aan Harvard haalden studenten na een les met de AI-tutor
  een mediaanscore van 4,5, tegenover 3,5 na een les actief leren. Ze deden er ook
  minder lang over: de mediaan was 49 minuten, tegenover 60 minuten in de klas. De tutor
  was daarvoor ontworpen. Hij leidde studenten deel per deel door elk probleem en
  steunde op oplossingen die de docenten vooraf hadden uitgeschreven. De auteurs raden
  zelf af om de les in de klas door AI te vervangen. Het
  [experiment met Khanmigo]({{ site.baseurl }}{% post_url 2026-08-30-nber-khanmigo-tweejarig-experiment %})
  in Amerikaanse middenscholen tempert de verwachtingen: daar gebruikten leerlingen de
  tutor amper.
- **Robot-Proof**{: .lbl .lbl-robotproof} Ming noemt dit *productive friction*. Haar model "Socrates" gaf nooit
  een antwoord en stelde alleen vragen. Studenten vonden het vervelend, maar werkten er
  beter door samen met het model.
- **In de les**{: .lbl .lbl-les} Gebruik waar mogelijk een tool die ontworpen is om te begeleiden. Werk
  je met een algemene chatbot, geef die dan vooraf een instructie mee. Een voorbeeld
  van ons, dat niet in een klas getest is:

> Je bent een tutor fysica voor een leerling van het secundair onderwijs. Geef nooit de
> uitkomst of een volledig uitgewerkte stap. Vraag eerst wat de leerling verwacht dat er
> gebeurt, en waarom. Vraag daarna welke grootheden gegeven zijn en welke wet volgens de
> leerling van toepassing is. Geef één hint of stel één vraag per beurt. Laat de leerling
> op het einde zelf de eenheid en de grootteorde van het antwoord controleren.

Ga na of de tool die je kiest past binnen de afspraken van je school over leeftijd en
privacy. Wat leerlingen met een schoolaccount mogen, lees je in
[dit overzicht]({{ site.baseurl }}{% post_url 2026-12-10-schoolit-ai-tools-schoolaccounts-leerlingen %}).

### 4. Laat leerlingen grafieken en figuren zelf lezen {#l4}

- **Onderzoek**{: .lbl .lbl-onderzoek} Op een toets over grafieken in de kinematica stelde ChatGPT-4 goede
  oplossingsstrategieën voor, maar had het moeite om de grafieken zelf juist af te lezen. De
  onderzoekers vragen voorzichtigheid bij wie het model als tutor wil inzetten voor
  zulke taken.
- **In de les**{: .lbl .lbl-les} Een grafiek lezen is een basisvaardigheid die je zonder AI inoefent.
  Laat leerlingen waarden, hellingen en oppervlaktes eerst zelf aflezen. Pas daarna kan
  een antwoord van AI dienen als iets om na te kijken: waar leest het model de grafiek
  anders dan jij?

### 5. Houd het practicum bij de leerling {#l5}

- **Onderzoek**{: .lbl .lbl-onderzoek} Leerlingen van 14 en 15 jaar die onderzoekstaken oplosten met ChatGPT,
  merkten vage uitleg vaak niet op en stopten vroeg met doorvragen. De onderzoekers
  spreken van een illusie van begrip.
- **Robot-Proof**{: .lbl .lbl-robotproof} Het begrip moet volgens Ming van de mens komen. Ze raadt aan om
  interessante problemen te laten rondslingeren, zoals een kapotte broodrooster met een
  schroevendraaier ernaast, en om ruimte te geven aan productief falen.
- **In de les**{: .lbl .lbl-les} Opstellen, meten, meetfouten inschatten en een besluit trekken doen
  leerlingen zelf. Een verslag dat AI schreef, toont niet of een leerling de proef
  begreep. Laat AI pas achteraf meedoen, als criticus van de methode: welke foutenbron
  zag ik over het hoofd?

### 6. Geef geregeld een slecht gesteld probleem {#l6}

- **Robot-Proof**{: .lbl .lbl-robotproof} Dit is het kernidee van het boek: de waarde van mensen verschuift naar
  problemen waarbij ook de vraag nog niet vastligt.
- **In de les**{: .lbl .lbl-les} Vier voorbeelden van ons staan hieronder.

{% include vak/fysica/problemen.html %}

Laat leerlingen eerst zelf de vraag scherpstellen, een model kiezen en hun aannames
opschrijven. AI komt pas daarna, als criticus (leidraad 2). Beoordeel het model en de
aannames mee, niet alleen de uitkomst.

### 7. Beoordeel redenering, vragen en fouten, en toets zonder AI {#l7}

- **Robot-Proof**{: .lbl .lbl-robotproof} Ming raadt leerkrachten aan om minder uitsluitend juiste antwoorden op
  goed gestelde problemen te beoordelen, goede vragen te belonen en productief falen aan
  te moedigen.
- **Onderzoek**{: .lbl .lbl-onderzoek} In PISA 2025 scoren leerlingen die AI schooltaken laten overnemen
  gemiddeld ongeveer 20 punten lager op wetenschappen. Dat is een samenhang, geen
  bewezen oorzaak.
- **In de les**{: .lbl .lbl-les} Toets wat leerlingen zonder AI kunnen. Geef bij een open opdracht een
  deel van de punten voor het gekozen model en de aannames. Laat leerlingen een
  oplossing mondeling toelichten, en laat ze af en toe een fout noteren die hen iets
  leerde. Dat laatste is onze vertaling van Mings *Failure Resume*.

### 8. Gebruik AI voor je eigen voorbereiding, en kijk alles na {#l8}

- **Praktijk**{: .lbl .lbl-nota} In de Nederlandse podcast het AI-tussenuurtje tonen twee leraren
  natuurkunde een voorbeeld uit hun praktijk. De ene toont een
  [racegame]({{ site.baseurl }}{% post_url 2026-09-27-podcast-ai-tussenuurtje-s03e06 %})
  waarin leerlingen power-ups verdienen door vragen over de lesstof te beantwoorden. De
  andere maakte met AI in een half uur
  [21 rollenkaarten over hemellichamen]({{ site.baseurl }}{% post_url 2026-10-04-podcast-ai-tussenuurtje-s03e07 %})
  voor een actieve werkvorm.
- **In de les**{: .lbl .lbl-les} AI voor de leerkracht is iets anders dan AI voor de leerling: jij hebt
  de vakkennis om de output te beoordelen. Reken elk gegenereerd vraagstuk en elke
  oplossing zelf na, en controleer figuren en grafieken voor je ze gebruikt.

## Wanneer zonder AI, wanneer met?

Dit overzicht is onze eigen vertaling van de leidraden hierboven.

| Lesfase | Zonder AI | Met AI, onder voorwaarden |
|---|---|---|
| Nieuw begrip opbouwen | Voorspellen, demonstratie en uitleg door de leerkracht | Na een eigen verklaring een andere uitleg vragen en die toetsen |
| Vraagstukken inoefenen | De eerste oefenreeks, in de klas en op papier | Verdere oefeningen met een tutor die stap voor stap begeleidt |
| Grafieken en figuren | Zelf aflezen en interpreteren | Een AI-antwoord nakijken op leesfouten |
| Practicum | Opstellen, meten en besluiten | AI als criticus van de methode, achteraf |
| Open problemen en modelleren | De vraag scherpstellen, een model en aannames kiezen | AI als criticus van het model |
| Toetsen | Altijd | Niet |
| Lesvoorbereiding door de leerkracht | Nakijken van alles wat AI maakte | Vraagstukken, varianten en werkvormen laten voorstellen |

## Wat we nog niet weten

- **Geen Vlaams klasonderzoek.** De studies komen uit Duitsland, Zweden, Frankrijk en de
  Verenigde Staten, en vooral uit het hoger onderwijs. Een fysicastudent is geen leerling van
  vijftien.
- **Het resultaat van Harvard is smal.** Het gaat om één vak, twee lessen en studenten
  van een selectieve universiteit. De tutor vroeg maanden ontwikkeling, de auteurs zijn
  ook de docenten van het vak, en wat studenten later nog wisten is niet gemeten.
- **Studies over fouten verouderen snel.** Welk model vandaag welke fout maakt, kunnen
  we niet uit onderzoek van 2023 afleiden.
- **Mings experiment ging niet over fysica.** Studenten deden voorspellingen over de
  toekomst. Het is een pilootstudie zonder peer review. Meer daarover in onze
  [bespreking van het boek]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %}).
- **Onze voorbeelden zijn niet getest.** De tutorinstructie, de werkvormen en de
  voorbeeldproblemen zijn voorstellen. Laat ons weten wat in jouw klas werkt, via de
  [Over-pagina]({{ '/over/' | relative_url }}).

## Bronnen

Bij artikels van deze site staan de oorspronkelijke publicaties telkens onderaan.

- Boek: [Robot-Proof (Vivienne Ming)]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %}), met alle bronnen over het boek en het experiment
- Kestin e.a., [AI tutoring outperforms in-class active learning](https://doi.org/10.1038/s41598-025-97652-6), Scientific Reports (2025)
- Dahlkemper, Lahme en Klein, [How do physics students evaluate artificial intelligence responses on comprehension questions?](https://doi.org/10.1103/PhysRevPhysEducRes.19.010142), Physical Review Physics Education Research (2023)
- Krupp e.a., [Unreflected Acceptance: Investigating the Negative Consequences of ChatGPT-Assisted Problem Solving in Physics Education](https://arxiv.org/abs/2309.03087), HHAI 2024
- Polverini en Gregorcic, [Performance of ChatGPT on the Test of Understanding Graphs in Kinematics](https://doi.org/10.1103/PhysRevPhysEducRes.20.010109), Physical Review Physics Education Research (2024), en de [vervolgstudie met acht chatbots](https://doi.org/10.3389/feduc.2024.1452414), Frontiers in Education (2024)
- Abdelghani e.a., [The Illusion of Understanding: How Middle-Schoolers Fail to Regulate Inquiry with ChatGPT in a Science Task](https://arxiv.org/abs/2505.01106), arXiv preprint (2025, herzien in 2026)
- Bitzenbauer, [ChatGPT in physics education: A pilot study on easy-to-implement activities](https://doi.org/10.30935/cedtech/13176), Contemporary Educational Technology (2023)
- [PISA 2025 en AI-gebruik]({{ site.baseurl }}{% post_url 2026-09-13-oecd-pisa-2025-ai-gebruik-wetenschappen %})
- [PNAS-studie: generatieve AI zonder vangrails kan het leren schaden]({{ site.baseurl }}{% post_url 2026-08-22-pnas-ai-zonder-vangrails %})
- [Tweejarig experiment met Khanmigo]({{ site.baseurl }}{% post_url 2026-08-30-nber-khanmigo-tweejarig-experiment %})
- [Gemini, Copilot en ChatGPT: wat mag met een schoolaccount]({{ site.baseurl }}{% post_url 2026-12-10-schoolit-ai-tools-schoolaccounts-leerlingen %})
- Podcast: het AI-tussenuurtje, [S03E06]({{ site.baseurl }}{% post_url 2026-09-27-podcast-ai-tussenuurtje-s03e06 %}) en [S03E07]({{ site.baseurl }}{% post_url 2026-10-04-podcast-ai-tussenuurtje-s03e07 %})

Andere vakken vind je op de pagina [AI per vak]({{ '/vak/' | relative_url }}).
