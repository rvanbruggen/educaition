# EducAItion

Dé hub voor AI en onderwijs in Vlaanderen en de wereld — nieuws, best practices,
academisch onderzoek, media en regelgeving, doorzoekbaar per niveau, vak, thema en regio.

**Live site:** [https://www.educaition.today](https://www.educaition.today)
*(voorheen [https://rvanbruggen.github.io/educaition/](https://rvanbruggen.github.io/educaition/); sinds v0.4.2 draait de site op het eigen domein, `url`/`baseurl` in `_config.yml` zijn hierop aangepast)*

Statische site, gebouwd met Jekyll en gehost op GitHub Pages. Geen backend, geen database.

## Vragen, opmerkingen of suggesties

Zoals vermeld op de [Over-pagina](https://www.educaition.today/over/) verloopt
feedback via GitHub:

- **Vragen of opmerkingen** over de inhoud van de site: open een
  [issue](https://github.com/rvanbruggen/educaition/issues) in deze repository.
- **Concrete verbeteringen** (een correctie, een nieuwe bron, een extra artikel,
  een nieuwe discussievraag): fork de repo en dien een
  [pull request](https://github.com/rvanbruggen/educaition/pulls) in. Gebruik daarbij
  alleen tags die in `_data/tags.yml` staan en vermeld altijd je bronnen.

## Structuur

- `_config.yml` — sitesetup (GitHub Pages-veilige plugins: feed, seo-tag, sitemap)
- `_data/tags.yml` — het gecontroleerde tagvocabularium (zes facetten: niveau, vak, thema, regio, type, doelgroep). Nieuwe tags alleen via dit bestand.
- `_posts/` — alle artikels, samenvattingen, academische publicaties en media-items, markdown met facet-front-matter
- `filter.html` + `search.json` — client-side facetfilter, geen server nodig
- `digest.html` — "Samengevat": overzicht van wekelijkse samenvattingen (posts met `type: digest` of `digest-internationaal`; URL blijft `/digest/`)
- `academisch.html` — Academische hoek (posts met `type: academische-publicatie`)
- `media.html` — Mediahoek: podcasts en vodcasts (posts met `type: podcast-vodcast`)
- `vak/` — "AI per vak" (proefversie): `index.md` met de tien uitgangspunten voor elk vak (`/vak/`) en één leidraad per vak: `wiskunde.md`, `fysica.md`, `biologie.md`, `aardrijkskunde.md` en `geschiedenis.md` (`/vak/<vak>/`). Gewone pagina's met `layout: page`, geen posts. De illustraties zijn includes in `_includes/vak/` (eigen HTML/CSS, stijlen onderaan het blok "AI per vak" in `assets/css/style.css`); die van wiskunde en de overzichtspagina staan er rechtstreeks in, die van de andere vakken in een map per vak (`_includes/vak/fysica/` enzovoort). Het vakkenoverzicht bovenaan `/vak/` is `_includes/vak/vakken.html`: voeg daar een kaart toe bij elk nieuw vak.

## Nieuw artikel toevoegen

Maak `_posts/JJJJ-MM-DD-titel.md` met front matter:

```yaml
---
title: "Titel"
date: 2026-08-19
niveau: [secundair-onderwijs]
vak: [vakoverschrijdend]
thema: [beleid-en-regelgeving]
regio: [vlaanderen]
type: nieuws
doelgroep: [leerkracht]
bron: https://...
---
```

Gebruik alleen slugs die in `_data/tags.yml` staan.

**Bronvermelding bij materiaal van derden** (cursussen, tools, lesmateriaal): voeg
`bron_naam` toe en het blok "Bron en credits" verschijnt onder het artikel
(`_includes/bronvermelding.html`). Optionele velden:

```yaml
bron_naam: Khan Academy
bron_makers:
  - {naam: "Code.org", url: "https://code.org/"}
  - {naam: "aiEDU"}
bron_taal: Engelstalig
bron_gebruik: "Wij beschrijven en linken door; het materiaal staat bij de bron."
bron_notitie: "Vermelding die de bron zelf vraagt, letterlijk overgenomen"
bron_notitie_url: https://...
bron_gecontroleerd: 2026-11-29
```

Vuistregel: beschrijf in eigen woorden en link door. Neem geen teksten, transcripties,
lesplannen, logo's of beelden van de bron over zonder uitdrukkelijke licentie of toestemming.

**Boekbesprekingen (Leeshoek):** posts met `type: boek` volgen een vast stramien:
een openingszin die op zichzelf leesbaar is (ze verschijnt als korte beschrijving in de
Leeshoek en de zoekindex), een cursieve regel die zegt waarop de bespreking gebaseerd
is, en daarna de koppen "In het kort", opbouw/kernideeën, "Wat zeggen recensenten?"
(lof én kritiek, met naam en bron), "Voor wie is dit boek?" en "Bronnen". Parafraseer
in eigen woorden, citeer hoogstens één korte zin per bron en markeer eigen
inschattingen als dusdanig. Vul in de front matter `auteur`, `uitgever` en `isbn` in.

**Interne links in artikels:** gebruik altijd
`[tekst]({{ site.baseurl }}{% post_url JJJJ-MM-DD-titel %})` — dus mét
`{{ site.baseurl }}` ervoor. Sinds v0.4.2 (eigen domein) staat `baseurl` leeg
in `_config.yml`, dus de prefix lost op naar niets — maar de link blijft
correct en toekomstbestendig als `baseurl` ooit weer een waarde krijgt.
De GitHub Action `check-links.yml` bouwt de site bij elke push en faalt op
kapotte interne links, zodat dit niet meer onopgemerkt live kan gaan.

## Lokaal draaien

```bash
bundle install
bundle exec jekyll serve
```

## Publiceren

Push naar `main` en activeer GitHub Pages (Settings → Pages → Deploy from branch → `main`).
