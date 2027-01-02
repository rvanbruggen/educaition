---
layout: page
title: "AI per vak: leidraden voor leerkrachten"
description: >-
  Wat betekent het onderzoek over AI en leren voor jouw vak? Tien uitgangspunten
  voor elke leerkracht, met bronnen, en leidraden voor wiskunde, fysica, biologie,
  aardrijkskunde en geschiedenis.
permalink: /vak/
---

De meeste artikels op EducAItion gaan over AI in het onderwijs in het algemeen. Maar een
leerkracht wiskunde staat voor andere keuzes dan een leerkracht Nederlands of
aardrijkskunde. In deze reeks vertalen we wat we verzamelden naar leidraden per vak:
hoe zet je AI zo in dat leerlingen er meer door leren, en hoe beperk je de schade die
AI aan het leren kan toebrengen?

*Dit is een proefversie. We begonnen op 30 november 2026 met wiskunde. Op 2 januari 2027
kwamen fysica, biologie, aardrijkskunde en geschiedenis erbij. Opmerkingen en
verbeteringen zijn welkom via de [Over-pagina]({{ '/over/' | relative_url }}).*

## Kies je vak

{% include vak/vakken.html %}

Elke vakleidraad bouwt voort op tien uitgangspunten die voor elk vak gelden. Die lees je
hieronder.

## Hoe lees je deze leidraden?

Elke leidraad steunt op drie soorten uitspraken. We houden ze bewust uit elkaar, zodat
je zelf kunt inschatten hoe stevig iets staat.

- **Onderzoek**{: .lbl .lbl-onderzoek} Een bevinding uit een studie die we op deze site bespraken, met link.
  Let op het soort studie: een gerandomiseerd experiment in een klas weegt zwaarder dan
  een preprint zonder peer review of een denkkader.
- **Robot-Proof**{: .lbl .lbl-robotproof} Een principe uit het boek van Vivienne Ming, dat we
  [uitgebreid bespraken]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %}).
  Het is een denkkader dat deels steunt op een pilootstudie met studenten. Het is geen
  bewezen klaspraktijk.
- **In de les**{: .lbl .lbl-les} Onze eigen vertaling naar de praktijk. Die is niet in een klas getest.
  Gebruik ze als vertrekpunt en toets ze aan je eigen ervaring en leerplan.

In de vakleidraden staat soms een grijs etiket, zoals **Praktijk**{: .lbl .lbl-nota} of
**Richtlijn**{: .lbl .lbl-nota}. Dat is een voorbeeld uit de praktijk of een aanbeveling
van een vakvereniging, en dus geen onderzoek.

## Tien uitgangspunten voor elk vak

{% include vak/overzicht.html %}

### 1. Beoordeel AI-gebruik op het denkwerk dat het van de leerling vraagt {#u1}

De vraag is niet of leerlingen AI gebruiken, maar wie het denkwerk doet.

{% include vak/patronen.html %}

- **Onderzoek**{: .lbl .lbl-onderzoek} De
  [Thermomix-analogie]({{ site.baseurl }}{% post_url 2026-09-13-arxiv-thermomix-analogie-generatieve-ai %})
  stelt voor om een AI-opdracht te beoordelen op de cognitieve activiteit die ze vraagt.
  Het is een denkkader, geen experiment. In
  [PISA 2025]({{ site.baseurl }}{% post_url 2026-09-13-oecd-pisa-2025-ai-gebruik-wetenschappen %})
  scoren leerlingen die AI inzetten om schooltaken over te nemen gemiddeld ongeveer 20
  punten lager op wetenschappen, terwijl wekelijks gebruik "om te leren" niet met lagere
  scores samenhangt. Dat is een samenhang, geen bewezen oorzaak.
- **Robot-Proof**{: .lbl .lbl-robotproof} Ming maakt hetzelfde onderscheid tussen AI die het denken vervangt en
  AI die het versterkt. In haar experiment diende de grootste groep, de "automators",
  gewoon het antwoord van het model in.

### 2. Betere prestaties met AI zijn nog geen beter leren {#u2}

Wat een leerling mét AI kan, zegt weinig over wat hij zonder AI heeft geleerd.

{% include vak/pnas.html %}

- **Onderzoek**{: .lbl .lbl-onderzoek} In de
  [PNAS-studie]({{ site.baseurl }}{% post_url 2026-08-22-pnas-ai-zonder-vangrails %})
  verbeterde een gewone chatbot de oefenprestaties, maar schaadde hij het leren zodra de
  AI wegviel. Het
  [evidentieoverzicht van de Europese Commissie]({{ site.baseurl }}{% post_url 2026-09-27-ec-friend-or-foe-generatieve-ai-leren %})
  komt tot dezelfde kernboodschap: AI kan prestaties verbeteren zonder dat er meer geleerd
  wordt.
- **In de les**{: .lbl .lbl-les} Meet geregeld wat leerlingen zonder AI kunnen, ook als ze AI bij het
  oefenen mochten gebruiken.

### 3. Eerst zelf denken, dan pas AI {#u3}

De volgorde doet ertoe: wie eerst zelf een poging doet, heeft iets om te verbeteren.

- **Robot-Proof**{: .lbl .lbl-robotproof} Ming raadt aan om altijd eerst een eigen versie te maken en AI daarna
  als strenge criticus in te zetten. Ze noemt dat de *Nemesis prompt*. AI geeft bij haar
  nooit het eindantwoord.
- **Onderzoek**{: .lbl .lbl-onderzoek} In een
  [experiment met universiteitsstudenten]({{ site.baseurl }}{% post_url 2026-08-22-arxiv-leereffect-generatieve-ai %})
  behielden studenten die AI om uitleg vroegen meer leerwinst dan studenten die AI de
  tekst lieten maken. Het gaat om een preprint.

### 4. Kies AI die vragen stelt in plaats van antwoorden geeft {#u4}

Een standaardchatbot is gebouwd om te helpen, en helpen betekent meestal: het antwoord
geven.

- **Onderzoek**{: .lbl .lbl-onderzoek} In een analyse van
  [14.637 chatbotantwoorden]({{ site.baseurl }}{% post_url 2026-08-30-arxiv-llm-tutor-scaffolding %})
  viel meer dan 95 procent in de categorieën "uitleggen" of "oplossen". Echt begeleiden
  kwam zelden voor. In de PNAS-studie vermeed een tutor met didactische vangrails de
  leerschade grotendeels, en volgens het overzicht van de Europese Commissie leveren
  educatieve AI-tools doorgaans betere leerresultaten op dan algemene chatbots.
- **Robot-Proof**{: .lbl .lbl-robotproof} Ming noemt dit *productive friction*. Ze trainde een model om alleen
  vragen te stellen. Studenten vonden dat vervelend, maar gingen er wel beter door
  samenwerken met het model.

### 5. Toegang volstaat niet: organiseer het gebruik {#u5}

Een goede tool aanbieden is geen didactiek.

{% include vak/khanmigo.html %}

- **Onderzoek**{: .lbl .lbl-onderzoek} In een
  [tweejarig experiment met Khanmigo]({{ site.baseurl }}{% post_url 2026-08-30-nber-khanmigo-tweejarig-experiment %})
  hielp de AI-tutor amper meer dan gewoon oefenen, omdat leerlingen hem nauwelijks
  gebruikten. In een
  [studie bij 2.379 studenten]({{ site.baseurl }}{% post_url 2026-10-04-edworkingpapers-ai-tutor-rct-universiteit %})
  leidde toegang tot een ingebouwde AI-tutor zelfs tot lagere cijfers en minder
  betrokkenheid. Dat laatste is een werkpaper zonder peer review.
- **In de les**{: .lbl .lbl-les} Plan vaste momenten, doe voor hoe een goed gesprek met een tutor eruitziet
  en bespreek achteraf wat leerlingen vroegen.

### 6. Maak uitbesteden zichtbaar, op het moment zelf {#u6}

Leerlingen merken vaak niet dat ze hun oefenkans weggeven.

- **Onderzoek**{: .lbl .lbl-onderzoek} In een
  [experiment met 704 deelnemers]({{ site.baseurl }}{% post_url 2026-09-20-arxiv-metacognitieve-feedback-cognitief-uitbesteden %})
  deed één kort bericht ("je vroeg meteen de oplossing") deelnemers duidelijk minder
  vaak het volledige antwoord opvragen (odds ratio 0,47), en verbeterde het de score op
  een test zonder hulp (odds ratio 1,51). Een
  puntenbeloning voor weinig hulp vragen had geen aantoonbaar effect. Het gaat om een
  preprint met volwassen deelnemers.

### 7. Beloon goede vragen en productieve fouten {#u7}

Als alleen het juiste antwoord punten oplevert, is het antwoord opvragen de logische
strategie.

- **Robot-Proof**{: .lbl .lbl-robotproof} Ming raadt leerkrachten aan om minder uitsluitend juiste antwoorden te
  beoordelen, goede vragen te belonen en ruimte te geven aan productief falen. Voor thuis
  stelt ze een *Failure Resume* voor: een lijst van mislukkingen en wat ze opleverden.

### 8. Geef leerlingen ook slecht gestelde problemen {#u8}

{% include vak/gesteld.html %}

- **Robot-Proof**{: .lbl .lbl-robotproof} Dit is de kern van het boek. Een goed gesteld probleem heeft een
  bekende methode en een antwoord dat je kunt nakijken, en daar zijn machines sterk in.
  Bij een slecht gesteld probleem (*ill-posed*) moet je eerst zelf de vraag scherpstellen
  en aannames kiezen. Daar ligt volgens Ming de toekomst van werk en onderwijs.
- **In de les**{: .lbl .lbl-les} Dat vraagt geen nieuw vak. Het volstaat om geregeld een opdracht te
  geven waarbij de vraag, de gegevens of de methode niet vooraf vastliggen.

### 9. Bouw de mens achter de vaardigheid {#u9}

- **Robot-Proof**{: .lbl .lbl-robotproof} Geen enkele vaardigheid is volgens Ming robotbestendig. Ze pleit voor
  *meta-learning*: de vermogens die het leren zelf mogelijk maken, zoals metacognitie,
  mindset, emotieregulatie en creativiteit. In haar experiment voorspelden
  nieuwsgierigheid, intellectuele bescheidenheid en perspectief nemen wie goed met AI
  samenwerkte. Welk model de studenten gebruikten, maakte weinig uit.
- **Onze kanttekening**{: .lbl .lbl-nota} Lees dit niet als een pleidooi tegen basiskennis. Ming noemt
  vakvaardigheden "gereedschap" dat ertoe doet, en zegt dat het begrip van de mens moet
  komen. De PNAS-studie toont net dat het opbouwen van die basis lijdt onder AI zonder
  vangrails.

### 10. Zorg dat elke leerling leert AI kritisch te gebruiken {#u10}

- **Onderzoek**{: .lbl .lbl-onderzoek} In PISA 2025 scoren leerlingen die op school leerden om AI-informatie te
  beoordelen licht hoger bij frequent gebruik, maar kansrijke leerlingen krijgen die kans
  vaker. De OESO waarschuwt voor een "AI-kloof". In de studie bij 2.379 studenten was het
  geschatte leerverlies groter bij studenten die als eerste in hun familie hoger onderwijs
  volgen.
- **Robot-Proof**{: .lbl .lbl-robotproof} Ming stelt dat de eigenschappen die robotbestendig maken historisch
  vooral voor een bevoorrechte minderheid weggelegd waren. Ze voegt eraan toe dat
  robotbestendig maken volgens haar niet draait om lessen AI-geletterdheid, maar om de
  omstandigheden waarin kinderen zich ontwikkelen.

## Wat deze uitgangspunten niet zijn

- **Geen bewezen recept.** Een deel van de studies zijn preprints of werkpapers zonder
  peer review. Bij elk uitgangspunt staat welke.
- **Weinig Vlaams klasonderzoek.** De meeste studies komen uit de Verenigde Staten of het
  hoger onderwijs. De Europese Commissie vraagt zelf om grootschalig en langlopend
  Europees onderzoek, omdat het effect op lange termijn nog onduidelijk is.
- **Geen vervanging van je leerplan of van de afspraken op je school.** Ga ook na of de
  tools die je kiest passen binnen het privacybeleid van je school.

## Leidraden per vak

- [Wiskunde]({{ '/vak/wiskunde/' | relative_url }}) (proefversie van 30 november 2026)
- [Fysica]({{ '/vak/fysica/' | relative_url }}) (proefversie van 2 januari 2027)
- [Biologie]({{ '/vak/biologie/' | relative_url }}) (proefversie van 2 januari 2027)
- [Aardrijkskunde]({{ '/vak/aardrijkskunde/' | relative_url }}) (proefversie van 2 januari 2027)
- [Geschiedenis]({{ '/vak/geschiedenis/' | relative_url }}) (proefversie van 2 januari 2027)

Per vak zochten we eerst vakspecifiek onderzoek en praktijkvoorbeelden. Dat onderzoek is
niet voor elk vak even sterk. Voor wiskunde bestaan meerdere gerandomiseerde studies,
voor fysica en biologie vonden we er telkens één. Voor aardrijkskunde en geschiedenis steunen we vooral op
tests van wat AI maakt, op kleine studies en op richtlijnen van vakverenigingen. In elke
leidraad staat daarom een rubriek "Wat we nog niet weten". Andere vakken volgen.

## Bronnen

Alle uitgangspunten steunen op artikels die we eerder op deze site bespraken. De
oorspronkelijke publicaties staan telkens onderaan die artikels.

- Boek: [Robot-Proof (Vivienne Ming)]({{ site.baseurl }}{% post_url 2026-11-30-boek-robot-proof %})
- [PNAS-studie: generatieve AI zonder vangrails kan het leren schaden]({{ site.baseurl }}{% post_url 2026-08-22-pnas-ai-zonder-vangrails %})
- [Europese Commissie: betere prestaties betekenen nog niet beter leren]({{ site.baseurl }}{% post_url 2026-09-27-ec-friend-or-foe-generatieve-ai-leren %})
- [PISA 2025 en AI-gebruik]({{ site.baseurl }}{% post_url 2026-09-13-oecd-pisa-2025-ai-gebruik-wetenschappen %})
- [De Thermomix-analogie]({{ site.baseurl }}{% post_url 2026-09-13-arxiv-thermomix-analogie-generatieve-ai %})
- [AI-toegang verhoogt testscores, vooral bij wie AI om uitleg vraagt]({{ site.baseurl }}{% post_url 2026-08-22-arxiv-leereffect-generatieve-ai %})
- [Studie van 14.637 chatbotantwoorden]({{ site.baseurl }}{% post_url 2026-08-30-arxiv-llm-tutor-scaffolding %})
- [Tweejarig experiment met Khanmigo]({{ site.baseurl }}{% post_url 2026-08-30-nber-khanmigo-tweejarig-experiment %})
- [Gerandomiseerde studie bij 2.379 studenten]({{ site.baseurl }}{% post_url 2026-10-04-edworkingpapers-ai-tutor-rct-universiteit %})
- [Metacognitieve feedback tegen het uitbesteden van denkwerk]({{ site.baseurl }}{% post_url 2026-09-20-arxiv-metacognitieve-feedback-cognitief-uitbesteden %})
