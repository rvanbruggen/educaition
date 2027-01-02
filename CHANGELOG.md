---
sitemap: false
---

# Changelog

Versienummer staat in `_config.yml` (`version`) en wordt getoond in de sitefooter,
samen met datum en uur van de laatste build (= laatste push naar `main`).

## 0.10.4 — 2027-01-02

- Homepage: kort artikel dat de vier nieuwe vakleidraden aankondigt (fysica, biologie,
  aardrijkskunde en geschiedenis) en vakleerkrachten uitnodigt om te reageren
  (`_posts/2027-01-02-ai-per-vak-vier-nieuwe-vakken.md`), met een eigen illustratie in
  de Mondriaan-look als thumbnail (`assets/img/ai-per-vak-vier-vakken.png`).

## 0.10.3 — 2027-01-02

- SEO-actieplan van de site gehaald: `SEO-ACTION-PLAN.md` staat nu in `_internal/`.
  Jekyll slaat mappen over die met een underscore beginnen, dus de pagina
  `/SEO-ACTION-PLAN/` bestaat niet meer.
- Nieuwe map `_internal/` voor interne werkdocumenten die niet op de site horen.

## 0.10.2 — 2027-01-02

- "AI per vak": vier nieuwe leidraden (proefversie) voor fysica (`/vak/fysica/`), biologie
  (`/vak/biologie/`), aardrijkskunde (`/vak/aardrijkskunde/`) en geschiedenis
  (`/vak/geschiedenis/`). Zelfde opbouw als wiskunde: in het kort, waarom het vak een
  bijzonder geval is, het vakspecifieke onderzoek in een tabel, acht leidraden met de
  etiketten Onderzoek, Robot-Proof en In de les, een overzicht "zonder AI of met", wat we
  nog niet weten en de bronnen.
- Per vak eigen illustraties (HTML/CSS, geen overgenomen beelden, telkens met
  bronvermelding) in `_includes/vak/<vak>/`: goed tegenover slecht gestelde problemen,
  kerncijfers, twee werkvormen en vier voorbeeldproblemen. Aardrijkskunde heeft daarnaast
  een figuur over kaarten uit AI en een grafiek over evaluatievormen, geschiedenis een
  figuur met afspraken per opdracht. De includes gebruiken alleen de kleurvariabelen van
  de site, geen vaste kleurcodes, en volgen dus de Mondriaan-look.
- `/vak/`: bovenaan een vakkenoverzicht met vijf kaarten (`_includes/vak/vakken.html`), de
  lijst "Leidraden per vak" onderaan is aangevuld, met een toelichting over hoe sterk het
  onderzoek per vak is. Nieuw grijs etiket "Richtlijn" voor aanbevelingen van
  vakverenigingen, naast het bestaande "Praktijk".

## 0.10.1 — 2027-01-02

- Sitemap opgeschoond: `/admin/` en `/SEO-ACTION-PLAN/` staan niet langer in
  `sitemap.xml` (`sitemap: false` in de front matter van `admin/index.html` en
  `SEO-ACTION-PLAN.md`). De pagina's zelf blijven bereikbaar.

## 0.10.0 — 2027-01-02

- Nieuwe look: Mondriaan-kleuren als accent. Rood, geel en blauw, zwarte lijnen en
  rechte hoeken verwijzen naar het Mondriaan-thema van de andere bruggen.com-sites.
  De lay-out en de lettertypes (Fraunces en Inter) blijven die van EducAItion.
  Verlopen, schaduwen en afgeronde hoeken zijn weg (`assets/css/style.css`).
- Kleur als tagsoort: blauw voor niveau, geel voor vak, rood voor thema, een zwarte
  lijn voor regio en grijs voor type.
- Header: "AI" in de naam staat op een geel blok, er loopt een kleurstrook onder de
  header en de link van de huidige pagina is onderlijnd (`_layouts/default.html`).
- Homepage: naast de intro staat een Mondriaan-compositie met het aantal artikels,
  samenvattingen, media-items en academische publicaties; de cijfers volgen
  automatisch het aantal posts. "Samengevat" en "Mediahoek" hebben een gekleurd
  kopblok (`index.html`).
- Logo: de knopen van het netwerk zijn gekleurde vierkanten (`assets/img/logo.svg`,
  `logo-512.png`); het deelbeeld voor sociale media volgt (`og-default.png`).
- "AI per vak" en "Ter discussie": illustraties en debatblokken gebruiken dezelfde
  drie kleuren (`_includes/vak/`).

## 0.9.2 — 2026-11-30

- Homepage: kort artikel dat de nieuwe sectie "AI per vak" aankondigt en vakleerkrachten
  en vakdidactici uitnodigt om te reageren (`_posts/2026-11-30-nieuw-ai-per-vak.md`), met
  een eigen illustratie als thumbnail (`assets/img/ai-per-vak.png`).

## 0.9.1 — 2026-11-30

- "AI per vak": illustraties toegevoegd aan `/vak/` en `/vak/wiskunde/`, allemaal eigen
  werk (HTML/CSS, geen overgenomen beelden) en telkens met bronvermelding in het
  onderschrift: een klikbaar overzicht van de tien uitgangspunten, de drie
  samenwerkingspatronen uit Robot-Proof, een grafiek bij de PNAS-studie (oefenen met AI
  tegenover de toets zonder AI), drie kerncijfers, het gebruik van Khanmigo, de
  hinttrap, goed tegenover slecht gestelde problemen, twee werkvormen en vier
  voorbeeldproblemen. De illustraties staan als includes in `_includes/vak/`.
- De labels **Onderzoek**, **Robot-Proof** en **In de les** zijn nu gekleurde etiketten.
- Bij de PNAS-studie staan nu de cijfers uit de studie (+48% en +127% bij het oefenen,
  -17% op de toets zonder AI), met Knowledge at Wharton als bron.
- Mobiel: de onderzoekstabel op `/vak/wiskunde/` wordt een reeks kaarten; andere brede
  tabellen krijgen leesbare kolommen en scrollen horizontaal.

## 0.9.0 — 2026-11-30

- Nieuwe sectie "AI per vak" (`/vak/`), als proefversie: tien uitgangspunten voor elk
  vak, telkens met de bron erbij, en een eerste vakleidraad voor wiskunde
  (`/vak/wiskunde/`) met negen leidraden, een overzicht van het wiskundeonderzoek op de
  site en een tabel "wanneer zonder AI, wanneer met". Elke uitspraak is gelabeld als
  **Onderzoek** (studie die we bespraken), **Robot-Proof** (principe uit het boek van
  Vivienne Ming) of **In de les** (onze eigen, niet-geteste vertaling). De sectie staat
  in de navigatie als "Per vak", nog niet op de homepage.
- Leeshoek: bespreking toegevoegd van *Robot-Proof* (Vivienne Ming, Wiley, 2026), in
  hetzelfde stramien als de andere boeken. Gebaseerd op inhoudsopgave, een vrijgegeven
  fragment, interviews en recensies, niet op de volledige tekst. De bespreking vermeldt
  uitdrukkelijk dat Mings eigen experiment een pilootstudie zonder peer review is en dat
  de cijfers erover per interview verschillen.
- CSS: basisopmaak voor tabellen en citaatblokken in posts en pagina's (voorheen
  ongestileerd; de site gebruikte ze nog niet).

## 0.8.4 — 2026-11-30

- Leeshoek (/media/#leeshoek): de vijftien boekbesprekingen zijn uitgebreid van een
  korte alinea tot een volwaardige bespreking van 500 tot 1000 woorden. Elke post
  volgt nu hetzelfde stramien: "In het kort" (wat, kernidee, relevantie voor
  onderwijs, kanttekening), opbouw en kernideeën van het boek, wat recensenten zeggen
  (lof én kritiek, telkens met naam en bron), voor wie het boek geschikt is, interne
  links naar verwante artikels en een lijst "Bronnen". De eerste zin van elke post
  bleef zo goed als ongewijzigd, omdat de Leeshoek en de zoekindex die als korte
  beschrijving gebruiken.
- De besprekingen zijn gebaseerd op uitgeversinformatie, inhoudsopgaven en recensies
  van derden, niet op de volledige tekst van de boeken. Dat staat bovenaan elke
  bespreking vermeld. Waar we geen onafhankelijke recensies vonden (vooral bij
  Nederlandstalige titels), zeggen we dat uitdrukkelijk. Eigen inschattingen zijn als
  dusdanig gemarkeerd.
- Correcties bij het nakijken van de bronnen: *Handboek AI-didactiek* is intussen aan
  een tweede, herziene druk toe (204 blz., ISBN 9789082661866); bij *Teaching with AI*
  is de bewering dat de tweede editie "Teach with AI" heet geschrapt, want de uitgever
  voert ze onder dezelfde titel; bij *Beter, leuker, sneller 2.0* stond een interne
  link zonder linktekst in de openingszin, waardoor de ruwe URL in de Leeshoek
  verscheen.
- Front matter: `isbn` en `uitgever` aangevuld waar ze ontbraken.

## 0.8.3 — 2026-11-30

- Ter discussie (/discussie/): de kaarten onder "De standpunten in dit debat" staan nu
  met hoogstens vijf per rij en worden gelijkmatig over de rijen verdeeld (acht
  standpunten worden 4 + 4, zes worden 3 + 3). Voorheen bepaalde enkel de schermbreedte
  het aantal kolommen, waardoor de kaarten smal werden en er een of twee op een tweede
  rij belandden. Het aantal kolommen wordt in `discussie.html` berekend en als `--kol`
  aan `.standpunten` meegegeven; op smalle schermen blijven het er automatisch minder.

## 0.8.2 — 2026-11-29

- Mediahoek (/media/): nieuw blok "Nieuw toegevoegd" bovenaan met de drie recentste
  podcast-/vodcastitems over beide taalgroepen heen (titel, datum en label
  Nederlandstalig/Internationaal, zonder ingebedde speler). Aanleiding: een nieuw
  internationaal item belandde onder de volledige Nederlandstalige lijst en was
  daardoor pas na lang scrollen zichtbaar.
- Mediahoek: springlinks onder de inleiding naar Nederlandstalige podcasts,
  internationale podcasts en de Leeshoek (nieuwe ankers `#podcasts-nederlandstalig`
  en `#podcasts-internationaal`; `#leeshoek` bestond al).
- Nieuw Mediahoek-item: Radar by nexxworks met Vivienne Ming (toegevoegd in PR #1).

## 0.8.1 — 2026-11-29

- Nieuw blok "Bron en credits" onder artikels die materiaal van derden beschrijven
  (cursussen, tools, lesmateriaal): nieuwe include `_includes/bronvermelding.html`,
  aangeroepen vanuit `_layouts/post.html`. Het blok verschijnt alleen als `bron_naam`
  in de front matter staat; bestaande posts met enkel `bron:` blijven ongewijzigd.
  Nieuwe front-matter-velden: `bron_naam`, `bron_makers` (lijst met `naam` en optioneel
  `url`), `bron_taal`, `bron_gebruik`, `bron_notitie`, `bron_notitie_url` en
  `bron_gecontroleerd`. Het blok toont de bron, de makers, een eventuele vermelding die
  de bron zelf vraagt en een vaste zin dat EducAItion onafhankelijk is en geen inhoud
  overneemt. Velden gespiegeld in `admin/config.yml`.
- Twee nieuwe artikels die het blok gebruiken: de cursus *AI for education* van Khan
  Academy (`type: gids-handleiding`) en de AI-tutor Khanmigo (`type: tool-review`).
  Beide beschrijven in eigen woorden en linken door; er is geen inhoud, logo of
  beeldmateriaal van de bron overgenomen.

## 0.8.0 — 2026-08-26

- Sveltia CMS toegevoegd als beheerinterface op `/admin/`: nieuwe map `admin/`
  met `index.html` (laadt de CMS-app via CDN) en `config.yml` (contentmodel).
  Inloggen gebeurt met een GitHub personal access token ("Sign In with Token");
  er is geen OAuth-server nodig. Wijzigingen via de CMS worden als commits op
  `main` bewaard en triggeren de normale GitHub Pages-build.
- Het CMS-contentmodel volgt het tagvocabularium uit `_data/tags.yml` (niveau,
  vak, thema, regio, type, doelgroep, incl. subniveaus), de Mediahoek-velden
  (`spotify_show`, `spotify_episode`, `youtube_id`) en de Leeshoek-velden
  (`auteur`, `uitgever`, Goodreads). Nieuwe tags: eerst in `_data/tags.yml`,
  daarna spiegelen in `admin/config.yml`.

## 0.7.1 — 2026-08-25

- Leeshoek toegevoegd aan de Mediahoek (/media/): 13 boekposts (5 Nederlandstalig,
  8 internationaal) met nieuw type `boek` in het tagvocabularium.
- Goodreads-context bij boeken: nieuwe include `goodreads-badge.html` toont de
  gemiddelde score en het aantal beoordelingen als context (geen ranking), alleen
  bij ≥ 25 beoordelingen; anders enkel een reviewlink. Frontmatter-velden:
  `goodreads_url`, `goodreads_rating`, `goodreads_ratings`, `goodreads_checked`.
- Homepage: het Mediahoek-paneel toont nu naast de vier recentste podcasts ook de
  twee recentste boeken uit de Leeshoek (label "Uit de Leeshoek", met
  Goodreads-context) en linkt rechtstreeks naar /media/#leeshoek; boekposts
  worden uitgesloten van de Artikels-lijst (type `boek` toegevoegd aan de
  uitsluitlijst, zoals podcasts en digests).
- Mediahoek herschikt in twee kolommen (nieuwe `.media-grid`, naar het model van
  `.home-grid`): podcasts & vodcasts links (2/3), Leeshoek rechts (1/3), elk met
  Nederlandstalig/Internationaal; gestapeld op schermen smaller dan 900px.

## 0.7.0 — 2026-08-25

- SEO-verbeteringen (prioriteit 3 uit SEO-ACTION-PLAN.md):
  - 17 statische, crawlbare tagpagina's: `/thema/<slug>/` (alle 9 thema's) en
    `/niveau/<slug>/` (de 8 niveaus die in posts voorkomen — geen lege
    pagina's), via nieuwe layout `_layouts/tag.html`. Automatisch in de
    sitemap; elke pagina linkt naar alle andere tagpagina's en naar /filter/.
    Regenereren na het taggen met een nieuw niveau:
    `python3 scripts/genereer-tagpaginas.py`.
  - Niveau- en themabadges op postpagina's zijn nu links naar die tagpagina's
    (`tag-badges.html` met `links=true`; homepage-badges blijven JS-filters).
  - "Lees ook"-blok op postpagina's: max. vier verwante artikels met een
    gedeeld thema.
  - FAQPage JSON-LD (schema.org) op /faq/, automatisch opgebouwd uit de
    details/summary-blokken.
  - Crawlbare "Blader per thema / onderwijsniveau"-links onderaan /filter/.

## 0.6.7 — 2026-08-25

- SEO-verbeteringen (prioriteit 2 uit SEO-ACTION-PLAN.md):
  - Homepagina-titel nu trefwoordrijk ("AI en onderwijs in Vlaanderen — nieuws,
    onderzoek en beleid") in plaats van "Home".
  - `lang: nl_BE` zodat og:locale correct is; `author`, `logo` en `social`
    toegevoegd voor volledige JSON-LD.
  - Standaard social share-afbeelding (`assets/img/og-default.png`, 1200×630)
    voor alle pagina's zonder eigen beeld; PNG-logo (`logo-512.png`) toegevoegd.
  - `/CHANGELOG/` uit de sitemap gehaald (`sitemap: false`).
  - Handgeschreven meta descriptions voor de vier digestposts.

## 0.6.6 — 2026-08-24

- Volledige eerste zin als fragment nu ook op de artikels-, academisch-, media-
  en digestpagina's — de logica staat in één gedeelde include
  (`_includes/eerste-zin.html`), die ook de homepage en search.json gebruiken;
  geen afgekapte halve zinnen meer waar dan ook

## 0.6.5 — 2026-08-24

- Fix: ook search.json wordt nu met een versieparameter geladen op de
  artikelspagina, zodat zoekdata (incl. thumbnails) na een release niet uit een
  verouderde browsercache komt

## 0.6.4 — 2026-08-24

- Artikelspagina (/filter/): zoekresultaten tonen nu dezelfde OG-thumbnails als
  de homepage — `image`-veld toegevoegd aan search.json, weergave in de
  resultatenlijst met dezelfde stijl en stille fallback

## 0.6.3 — 2026-08-24

- Fix: woorden in artikelfragmenten plakten aan elkaar wanneer de brontekst een
  regeleinde bevatte ("hetlerarenplatform") — `normalize_whitespace` in plaats
  van `strip_newlines`

## 0.6.2 — 2026-08-24

- Homepage: maximaal 15 artikels in de lijst
- Artikelkaarten: het fragment is nu de volledige eerste zin van de post — geen
  afgekapte halve zinnen of woorden meer
- De intropagraaf loopt over de volledige paginabreedte

## 0.6.1 — 2026-08-24

- Fix: de stylesheet wordt nu geladen met een versieparameter
  (`style.css?v=<versie>`) zodat browsers na elke release de nieuwe CSS ophalen —
  bezoekers met een gecachete oude stylesheet zagen de artikelthumbnails op
  natuurlijke grootte, wat de homepage-layout brak
- Artikelthumbnails: uniforme grootte, relatief aan de pagina — maximaal 15% van
  de schermbreedte (clamp 120-216px), 16:9 bijgesneden

## 0.6.0 — 2026-08-24

- Homepage visueler: artikelkaarten tonen nu een thumbnail — het Open
  Graph-beeld van het bronartikel, rechtstreeks gehotlinkt (geen kopieën in de
  repo), lazy-loaded, zonder referrer, en met stille fallback als een beeld
  ontbreekt of verdwijnt; 26 bestaande posts kregen een `image:`-veld en de
  dagelijkse artikeltaak neemt het veld voortaan automatisch mee
- Nieuw mediapaneel in de rechterkolom: de vier recentste podcast-/vodcastposts
  met ingebedde Spotify-/YouTube-spelers, onder het digestpaneel
- Digestpaneel niet langer sticky (er staan nu twee panelen in de kolom)

## 0.5.4 — 2026-08-24

- Herpositionering: de site presenteert zich voortaan als "dé hub voor AI en
  onderwijs in Vlaanderen en de wereld" in plaats van als wekelijkse samenvatting —
  nieuwe kop en uitgebreidere intro op de homepage, aangepaste meta-description
  (`_config.yml`), README en Over-pagina
- Over-pagina: legt nu uit hoe de site evolueerde van wekelijkse nieuwssamenvatting
  naar verzamelpunt voor artikels, academisch onderzoek, media en regelgeving

## 0.5.3 — 2026-08-24

- Homepage: themakiezer onder de kop "Artikels" — klikbare pills filteren de
  artikellijst ter plekke, met teller; ook de pills op de artikelkaarten zelf zijn
  nu selecteerbaar als filter
- "Verkennen" heet voortaan "Artikels" (nav en paginatitel); de URL `/filter/`
  blijft ongewijzigd, dus geen gebroken links
- Artikelspagina: de badges in de zoekresultaten krijgen nu dezelfde kleuren per
  facet (niveau, vak, thema, regio, type) als op de homepage

## 0.5.2 — 2026-08-24

- Samengevat: dubbele week 34-edities opgeruimd — de digesttaak liep tweemaal,
  waardoor er per markt twee posts met dezelfde slug bestonden (URL-conflict op
  `/2026/08/digest-week-34/` en `/2026/08/digest-internationaal-week-34/`)
- Vlaanderen: de editie van 19/08 verwijderd; haar drie items zitten integraal in
  "Samengevat, week 34" van 23/08
- Internationaal: de vier items van 19/08 (Ohio, STUDENTS FIRST Act, VK-cijfers,
  EU-OESO AI-geletterdheidskader) samengevoegd in de editie van 23/08 als items 5-8;
  de post van 19/08 verwijderd — geen inhoud verloren

## 0.5.1 — 2026-08-24

- Mediahoek: ingebedde spelers — Spotify-showspelers en privacyvriendelijke
  YouTube-embeds (youtube-nocookie.com) via nieuwe front-matterattributen
  `spotify_show`, `spotify_episode` en `youtube_id`; spelers verschijnen op de
  postpagina én inline op /media/ (nieuwe include `embed-player.html`, lazy loading)
- Mediahoek: dubbele vermelding samengevoegd — "AI en Onderwijs" en "Onderwijs & AI
  (Metis)" bleken dezelfde podcast van Metis Onderwijsadvies te zijn; één post blijft
  over, met hosts en alle luisterlinks
- Opmerking: de wijzigingen aan include/layout/CSS werden op 2026-08-23 al
  meegecommit door een geplande taak (commit "New run")

## 0.5.0 — 2026-08-22

- Nieuwe sectie "Academische hoek" (`/academisch/`): Nederlandstalige samenvattingen
  van wetenschappelijk onderzoek over AI in het onderwijs (nieuw posttype
  `academische-publicatie`), met zes startpublicaties
- Nieuwe sectie "Mediahoek" (`/media/`): podcasts en vodcasts over AI in het
  onderwijs, Nederlandstalig en internationaal (nieuw posttype `podcast-vodcast`),
  met tien startitems
- "Digest" heet overal op de site voortaan "Samengevat" (nav, homepage, pagina- en
  filterlabels); URL's en tag-slugs blijven ongewijzigd, dus geen gebroken links
- Homepage: academische en mediaposts verschijnen niet in de artikellijst — ze
  hebben hun eigen secties
- Git: credential helper gebruikt nu een relatief pad, zodat pushes uit elke
  sessie werken

## 0.4.2 — 2026-08-20

- Fix: `url`/`baseurl` in `_config.yml` stonden nog op de oude GitHub Pages
  project-URL (`rvanbruggen.github.io/educaition`) i.p.v. het eigen domein —
  alle interne links, afbeeldingen en de canonical/OG-tags gaven 404's op
  `www.educaition.today`
- `url` staat nu op `https://www.educaition.today`, `baseurl` is leeg

## 0.4.1 — 2026-08-19

- Mobiel: hamburgermenu in de header (CSS-only, werkt zonder JavaScript) —
  navigatie en zoekbalk klappen open/dicht op schermen tot 768px
- Verkennen: "Alle digests"-optie in de Type-filter (matcht Vlaamse én
  internationale digests)

## 0.4.0 — 2026-08-19

- Homepage: gebruikt nu 90% van de schermbreedte (header en footer ook)
- Homepage: tweekolomslayout — artikels links, digests rechts in een eigen
  gekleurd paneel (sticky), met labels Vlaanderen/Internationaal per digest
- Internationale digest toegevoegd (week 34) + type `digest-internationaal`;
  digestpagina gegroepeerd per soort
- Wekelijkse geplande taak: elke zondag 18:00 onderzoek + draft van beide digests

## 0.3.1 — 2026-08-19

- Fix: interne links in de digest misten de baseurl-prefix (`post_url` voegt die
  niet zelf toe op Jekyll 3.x) en gaven 404's
- Preventie: GitHub Action toegevoegd die bij elke push de site bouwt en alle
  interne links controleert (html-proofer); redactieregel toegevoegd aan README
- README en Over-pagina: link naar de live site en feedbackprocedure (issues/PR's)

## 0.3.0 — 2026-08-19

- Volledige-tekstzoekfunctie: zoekbalk in de header (gaat naar `/filter/?q=…`) en
  live zoeken op de Verkennen-pagina, gecombineerd met de facetfilters
- Zoekindex uitgebreid met de volledige artikeltekst (`search.json`)
- Zoektermen worden gemarkeerd in de resultaten; zoekopdracht zit in de URL en is deelbaar
- "Ter discussie": duidelijkere visuele scheiding per debat (genummerde, gekleurde blokken + index)
- Logo: datalijnen toegevoegd op de rechterpagina van het boek

## 0.2.0 — 2026-08-19

- FAQ toegevoegd (drie perspectieven: lerenden, leerkrachten, directies), volledig gesourced
- "Ter discussie"-sectie toegevoegd: open vragen met standpunten en bronnen, zonder antwoorden (`_data/discussies.yml`)
- Versionering: versienummer + laatst-bijgewerkt-timestamp in de footer
- Nieuwe look & feel: logo, typografie (Fraunces/Inter), warmer kleurenpalet

## 0.1.0 — 2026-08-19

- Eerste scaffold: Jekyll-site met zes-facettaxonomie (`_data/tags.yml`)
- Client-side facetfilter (`filter.html` + `search.json`)
- Wekelijkse digest-structuur en vier eerste artikels
- Fix: `baseurl` voor GitHub Pages project page
