---
layout: page
title: "AI in de les aardrijkskunde: leidraad voor leerkrachten (proefversie)"
description: >-
  Acht leidraden om AI in de les aardrijkskunde zo in te zetten dat leerlingen er meer
  door leren, met het onderzoek erachter en de principes uit Robot-Proof van Vivienne Ming.
permalink: /vak/aardrijkskunde/
---

Aardrijkskunde werkt met kaarten, cijfers en wat je op het terrein ziet. Een chatbot
beschrijft elke streek ter wereld in vlotte zinnen en tekent er een kaart bij. Die
beschrijving kan eenzijdig zijn en die kaart kan fouten bevatten die je pas ziet als je
de streek kent. Deze leidraad vertaalt onze
[tien uitgangspunten]({{ '/vak/' | relative_url }}) naar de les aardrijkskunde, met
extra aandacht voor de principes uit
[Robot-Proof]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %}) van
Vivienne Ming.

*Proefversie van 2 januari 2027, bedoeld voor leerkrachten aardrijkskunde in het
secundair onderwijs. Bij elke leidraad staat wat uit **onderzoek** komt, wat een
principe uit **Robot-Proof** is en wat onze eigen vertaling **in de les** is. Die
vertaling is niet in een klas getest.*

## In het kort

- Laat leerlingen eerst zelf kijken: naar de kaart, de gegevens en het landschap.
- Gebruik AI niet als atlas. Kaarten en cijfers haal je uit een gezaghebbende bron.
- Vraag bij elke beschrijving van een streek welke plaatsen en stemmen ontbreken.
- Houd veldwerk en terreinwaarneming bij de leerling.
- Geef geregeld een slecht gesteld ruimtelijk probleem en beoordeel ook het proces.

## Waarom aardrijkskunde een bijzonder geval is

Dit is onze eigen redenering. Een deel van het vak is goed gesteld: een kaart lezen, een
klimatogram aflezen, een begrip omschrijven. De vragen waar het vak naartoe werkt, zijn
ruimtelijke vraagstukken waar meer dan één antwoord verdedigbaar is.

{% include vak/aardrijkskunde/gesteld.html %}

- **Een kaart straalt gezag uit.** Wat op een kaart staat, nemen we snel voor waar aan.
  Net daarom is een kaart uit AI riskant: in het onderzoek hieronder klopte de vorm
  vaker dan de inhoud.
- **De eigen omgeving is controleerbaar.** Leerlingen kunnen een bewering over hun
  gemeente nagaan op het terrein. Dat maakt de eigen streek een goed vertrekpunt om AI
  te leren controleren.

## Wat zegt het onderzoek over AI en aardrijkskunde?

{% include vak/aardrijkskunde/kaarten.html %}

| Studie | Wie en wat | Wat we eruit meenemen |
|---|---|---|
| [Thematische kaarten uit AI](https://doi.org/10.5194/ica-abs-12-132-2026) | 704 kaarten uit acht AI-tools, beoordeeld door onderzoekers van de Universiteit van Warschau, congresbijdrage | Titel, stijl, lay-out en dekking scoorden het best. De thematische gegevens, de plaatsnamen en de grenzen scoorden het zwakst. Welke tool de kaart maakte, woog het zwaarst door in de kwaliteit. |
| [Kaarten en beeldgeneratoren](https://www.jstage.jst.go.jp/article/mit/42/3/42_94/_article/-char/en) | Experiment met beeldgeneratoren, stand december 2023 | Een wereldkaart lukte geloofwaardig, een kaart op de schaal van een stad niet. De beelden leken op kaarten, maar bevatten geen geografische informatie. |
| [Geografische vertekening](https://arxiv.org/abs/2402.02680) | Test van taalmodellen door onderzoekers van Stanford, gepubliceerd op de conferentie ICML 2024 | De modellen schatten meetbare kenmerken van plaatsen vaak goed in. Bij subjectieve vragen, zoals over de intelligentie of de moraal van inwoners, scoorden plaatsen met lagere welvaart systematisch slechter, bijvoorbeeld het grootste deel van Afrika. |
| [ChatGPT is geen rekenmachine](https://arxiv.org/abs/2307.03196) | Geografen van de universiteiten van Utrecht en Wageningen, met een eerste test van ChatGPT op vragen uit geografie en GIS, preprint uit 2023 | De gedachte dat je de lagere leerdoelen aan AI kunt overlaten en alleen nog de hogere toetst, noemen de auteurs naïef. Ze vragen controle bij toetsing en begeleiding. |
| [Evaluatie in de geografieopleiding](https://doi.org/10.1080/03098265.2026.2628342) | Bevraging bij 130 bachelorstudenten aan één Britse universiteit, met 20 interviews | 80 procent gebruikte ChatGPT al voor studiewerk. Studenten verkiezen projectwerk en veldwerk als evaluatievorm en vinden die moeilijker uit te besteden aan AI. |
| [ChatGPT of Google in het vijfde leerjaar](https://doi.org/10.48088/ejg.m.bue.17.2.034.048) | 45 leerlingen lager onderwijs in Spanje, drie lessen over een noodweer, één klas met ChatGPT en één met Google | Na de lessen was er geen verschil tussen de groepen. De klas met ChatGPT ging vooruit op de open vragen, maar begon ook lager. De klassen zijn niet door het lot samengesteld. |
{: .tabel-stapel}

Over aardrijkskunde in het secundair onderwijs vonden we geen gerandomiseerd
klasonderzoek. Het materiaal hierboven gaat vooral over de kwaliteit van wat AI maakt en
over hoger onderwijs. Wat beeldgeneratoren kunnen, verandert bovendien snel.

## Acht leidraden voor de les aardrijkskunde

### 1. Laat leerlingen eerst zelf kijken {#l1}

- **Robot-Proof**{: .lbl .lbl-robotproof} Bij Ming maakt een leerling altijd eerst zelf een versie. AI geeft
  nooit het eindantwoord.
- **Onderzoek**{: .lbl .lbl-onderzoek} De
  [PNAS-studie]({{ site.baseurl }}{% post_url 2026-08-22-pnas-ai-zonder-vangrails %})
  toonde voor wiskunde dat oefenen met een gewone chatbot het leren schaadt zodra de AI
  wegvalt. Voor aardrijkskunde is dat niet onderzocht.
- **In de les**{: .lbl .lbl-les} Laat leerlingen een kaart, een luchtfoto, een klimatogram of een
  tabel eerst zelf beschrijven: wat zie ik, welk patroon valt op, en welke verklaring
  vermoed ik? Wie AI wil gebruiken, toont eerst die eigen waarneming.

### 2. Gebruik AI niet als atlas {#l2}

- **Onderzoek**{: .lbl .lbl-onderzoek} In de studie met 704 kaarten waren net de gegevens, de plaatsnamen en
  de grenzen het zwakst. Tomoya Hanibuchi stelde eind 2023 vast dat beeldgeneratoren iets maken
  dat op een kaart lijkt, zonder de geografische informatie.
- **Praktijk**{: .lbl .lbl-nota} In het Vlaamse werkboek aardrijkskunde Telescoop 2 stond een
  [AI-beeld van een neushoorn]({{ site.baseurl }}{% post_url 2026-03-11-vrt-neushoorn-ai-beeld-schoolboek %})
  met anatomische fouten, dat leerlingen opmerkten. In de zomer van 2026 voegde Google
  generatieve AI toe aan Google Earth, waarmee je geloofwaardige maar verzonnen
  satellietbeelden kon maken. Volgens James Cheshire, hoogleraar aan University College London,
  draaide het bedrijf dat binnen een dag terug.
- **In de les**{: .lbl .lbl-les} Spreek af dat kaarten, satellietbeelden en cijfers uit een atlas of
  een officiële bron komen, met bronvermelding. Een kaart uit AI is geen bron. Ze is wel
  bruikbaar als oefening: laat leerlingen nagaan wat er niet klopt.

{% include vak/aardrijkskunde/werkvormen.html %}

### 3. Vraag welke plaatsen en stemmen ontbreken {#l3}

- **Onderzoek**{: .lbl .lbl-onderzoek} Taalmodellen weten veel over plaatsen, maar oordelen systematisch
  negatiever over plaatsen met lagere welvaart zodra de vraag subjectief wordt. Hoe
  sterk dat speelt, verschilt van model tot model.
- **Robot-Proof**{: .lbl .lbl-robotproof} In Mings experiment voorspelde perspectief nemen mee wie goed met AI
  samenwerkte.
- **In de les**{: .lbl .lbl-les} Laat leerlingen een AI-beschrijving van een land of een wijk naast
  cijfers en een lokale bron leggen. Welke kenmerken krijgen veel aandacht, welke
  ontbreken, en uit wiens standpunt is dit geschreven?

### 4. Houd veldwerk en terreinwaarneming bij de leerling {#l4}

- **Onderzoek**{: .lbl .lbl-onderzoek} Britse geografiestudenten noemen veldwerk en projectwerk het vaakst
  als evaluatievorm die ze verkiezen, en ze vinden die moeilijker uit te besteden aan
  AI. De docent uit de studie herwerkte een vak fysische geografie tot een project
  waarin studenten zelf gegevens over luchtkwaliteit verzamelen, analyseren en
  voorstellen.
- **Robot-Proof**{: .lbl .lbl-robotproof} Het begrip moet volgens Ming van de mens komen. De waarde van mensen
  verschuift naar problemen waarbij ook de vraag nog niet vastligt.
- **In de les**{: .lbl .lbl-les} Waarnemen, meten, schetsen en mensen bevragen op het terrein doen
  leerlingen zelf. Laat AI pas achteraf meedoen, als criticus: welke waarneming
  ontbreekt nog, en welke andere verklaring is mogelijk?

### 5. Laat AI het ruimtelijk voorstel aanvallen {#l5}

- **Robot-Proof**{: .lbl .lbl-robotproof} Met de *Nemesis prompt* vraag je AI om je eigen werk als strenge
  criticus aan te vallen. Daarna beslis je zelf welke kritiek terecht is.
- **Onderzoek**{: .lbl .lbl-onderzoek} In de Spaanse studie analyseerden leerlingen van het vijfde leerjaar
  krantenartikels en beelden over een noodweer die met AI waren gemaakt, met bewust
  ingebouwde fouten in de beelden. Of ze daarbij ChatGPT of Google gebruikten, maakte op
  het einde geen verschil.
- **In de les**{: .lbl .lbl-les} Bij een ruimtelijk vraagstuk werkt een leerling eerst een eigen
  voorstel uit. Daarna vraagt hij AI om tegenargumenten en om betrokkenen die hij vergat.
  De leerling beslist wat hij aanpast, en verantwoordt dat.

### 6. Geef geregeld een slecht gesteld ruimtelijk probleem {#l6}

- **Robot-Proof**{: .lbl .lbl-robotproof} Dit is het kernidee van het boek: bij een slecht gesteld probleem moet
  je eerst zelf de vraag scherpstellen en aannames kiezen.
- **In de les**{: .lbl .lbl-les} Vier voorbeelden van ons staan hieronder.

{% include vak/aardrijkskunde/problemen.html %}

Laat leerlingen eerst zelf de vraag scherpstellen en beslissen welke kaarten, cijfers en
waarnemingen ze nodig hebben. AI komt pas daarna, als criticus (leidraad 5).

### 7. Toets zonder AI en beoordeel het proces {#l7}

{% include vak/aardrijkskunde/evaluatie.html %}

- **Onderzoek**{: .lbl .lbl-onderzoek} De geografen uit Utrecht en Wageningen waarschuwen dat je de lagere
  leerdoelen niet zomaar aan AI kunt overlaten om alleen nog de hogere te toetsen. Ze
  vragen controle bij toetsing en begeleiding. De Britse studie raadt aan om het proces mee te beoordelen,
  met tussentijdse versies, een veldwerkdagboek en een mondelinge verdediging.
- **Robot-Proof**{: .lbl .lbl-robotproof} Ming raadt leerkrachten aan om goede vragen te belonen en ruimte te
  geven aan productief falen.
- **In de les**{: .lbl .lbl-les} Toets kaartvaardigheden en basiskennis zonder AI. Vraag bij een
  onderzoeksopdracht ook het logboek, de schetsen en de ruwe gegevens, en laat leerlingen
  hun keuzes mondeling toelichten.

### 8. Gebruik AI voor je eigen voorbereiding, en kijk alles na {#l8}

- **Praktijk**{: .lbl .lbl-nota} Het voorval met de neushoorn toont dat een fout AI-beeld ook in
  gedrukt lesmateriaal kan belanden.
- **In de les**{: .lbl .lbl-les} AI voor de leerkracht is iets anders dan AI voor de leerling: jij hebt
  de vakkennis om de output te beoordelen. Controleer elke kaart, elk cijfer en elk
  beeld voor je ze gebruikt, en vermeld de echte bron.

## Wanneer zonder AI, wanneer met?

Dit overzicht is onze eigen vertaling van de leidraden hierboven.

| Lesfase | Zonder AI | Met AI, onder voorwaarden |
|---|---|---|
| Kaart, beeld en gegevens lezen | Zelf beschrijven en een patroon zoeken | Na de eigen beschrijving een andere verklaring vragen en die nagaan |
| Kaarten en cijfers opzoeken | Atlas en officiële bronnen | Een kaart uit AI als oefening in het opsporen van fouten |
| Een streek of land bestuderen | Cijfers en lokale bronnen | Een AI-beschrijving beoordelen op wat ontbreekt |
| Veldwerk | Waarnemen, meten en bevragen | AI als criticus van de waarnemingen, achteraf |
| Ruimtelijke vraagstukken | De vraag scherpstellen en een eigen voorstel maken | AI als criticus van het voorstel |
| Toetsen | Altijd | Niet |
| Lesvoorbereiding door de leerkracht | Nakijken van alles wat AI maakte | Opdrachten, casussen en werkvormen laten voorstellen |

## Wat we nog niet weten

- **Weinig klasonderzoek, en geen Vlaams.** Voor aardrijkskunde in het secundair
  onderwijs vonden we geen gerandomiseerde studie. De studie uit het lager onderwijs is
  klein en niet gerandomiseerd.
- **De studie over kaarten is een congresbijdrage.** We lazen de samenvatting, zonder de
  scores per tool.
- **De bevraging bij studenten is beschrijvend.** Ze komt van één opleiding en zegt wat
  studenten verkiezen, niet wat beter werkt.
- **Wat AI met kaarten kan, verandert snel.** De vaststellingen over beeldgeneratoren
  dateren van 2023 tot 2026.
- **Mings experiment ging niet over aardrijkskunde.** Studenten deden voorspellingen
  over de toekomst. Het is een pilootstudie zonder peer review. Meer daarover in onze
  [bespreking van het boek]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %}).
- **Onze voorbeelden zijn niet getest.** De werkvormen en de voorbeeldproblemen zijn
  voorstellen. Laat ons weten wat in jouw klas werkt, via de
  [Over-pagina]({{ '/over/' | relative_url }}).

## Bronnen

Bij artikels van deze site staan de oorspronkelijke publicaties telkens onderaan.

- Boek: [Robot-Proof (Vivienne Ming)]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %}), met alle bronnen over het boek en het experiment
- Sobczak en Gołębiowska, [Information Distortion and Cartographic Quality in AI-Generated Thematic Maps](https://doi.org/10.5194/ica-abs-12-132-2026), Abstracts of the International Cartographic Association (2026)
- Hanibuchi, [Maps, Geographic Information, and Generative AI](https://www.jstage.jst.go.jp/article/mit/42/3/42_94/_article/-char/en), Medical Imaging Technology (2024) (we lazen de samenvatting)
- Manvi e.a., [Large Language Models are Geographically Biased](https://arxiv.org/abs/2402.02680), Proceedings of the 41st International Conference on Machine Learning (2024)
- Scheider, Bartholomeus en Verstegen, [ChatGPT is not a pocket calculator: Problems of AI-chatbots for teaching Geography](https://arxiv.org/abs/2307.03196), arXiv preprint (2023) (we lazen de samenvatting)
- Yang, [Advancements in artificial intelligence and the reframing of student assessment in geography education](https://doi.org/10.1080/03098265.2026.2628342), Journal of Geography in Higher Education (2026)
- Bueno-Picazo en Tirado-Olivares, [Generative AI in Geography Education: Content Creation and Conversational AI-Supported Learning to Promote Environmental Awareness](https://doi.org/10.48088/ejg.m.bue.17.2.034.048), European Journal of Geography (2026)
- James Cheshire, [Adding an AI tool to Google Earth shook our trust in maps](https://www.ucl.ac.uk/news/2026/aug/comment-adding-ai-tool-google-earth-shook-our-trust-maps), UCL News, 6 augustus 2026, overgenomen van The Conversation
- [AI-gegenereerd nepbeeld sluipt in schoolboek]({{ site.baseurl }}{% post_url 2026-03-11-vrt-neushoorn-ai-beeld-schoolboek %})
- [PNAS-studie: generatieve AI zonder vangrails kan het leren schaden]({{ site.baseurl }}{% post_url 2026-08-22-pnas-ai-zonder-vangrails %})

Andere vakken vind je op de pagina [AI per vak]({{ '/vak/' | relative_url }}).
