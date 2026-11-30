# Handoff: tuinplan.md opschonen

*Opgesteld 30 november 2026 in het project Tuin. Akkoord van de eigenaar op 30 november 2026 (voorstel 9 uit de planalyse): "tuinplan.md opschonen, met de besluitgeschiedenis in een apart besluitenlog", in een aparte sessie.*

## Doel

`tuinplan/tuinplan.md` is gegroeid tot ±100 KB. Het bestand is vooral moeilijk te lezen doordat er overal geschiedenis in staat ("besloten 14 november…", "bijgewerkt 25 november…", "was eerder…", doorgestreepte stappen). Sinds 25 november 2026 is de Google Sheet "Tuinapp" de bron van waarheid voor planten, plekken, beplanting, onderhoud en taken. Het plan is nu de **uitleg en het ontwerp**.

Het resultaat moet een plan zijn dat de **huidige stand** beschrijft: wat er staat of komt, waar, waarom en hoe je het onderhoudt. De geschiedenis gaat naar een besluitenlog. Er mag geen besluit verloren gaan.

## Afspraken die gelden

- Antwoord in het Nederlands. Benoem beslissingen eerst en leg ze pas vast na bevestiging. **Laat de nieuwe opzet en de keuzes hieronder eerst aan de eigenaar zien, voordat je gaat schrijven.**
- Het project Tuin schrijft alleen in `tuinplan/`, `docs/projectcontext.md` en `overdracht/` (zie `CLAUDE.md`). Niet in `data/`, `scripts/`, `CLAUDE.md`, `README.md` of de app-bestanden.
- De repo is openbaar: geen namen, adressen of details van de thuisinfrastructuur.
- Opschonen is **redactie, geen nieuw besluit**. Verander geen planten, plekken, aantallen of maanden. Kom je een tegenstrijdigheid met de Sheet tegen, meld die dan als voorstel, en los hem pas op na akkoord (dan in de Sheet én in het plan, en daarna moet *Controle* op 0 staan).
- De HTML (`tuinplan/index.html`) valt hierbuiten. Die wordt alleen op verzoek bijgewerkt.
- Commits direct op `main`, klein en per stap, met een Nederlandse omschrijving.

## Stand op 30 november 2026

Omvang per hoofdstuk (in tekens, ongeveer):

| Hoofdstuk | Omvang | Opmerking |
|---|---|---|
| Kop (regel 1–36: vastlegging, *Bijgewerkt*-, *Vervallen*- en *besloten*-alinea's) | ±8.000 | Vrijwel alles geschiedenis of dubbel met de hoofdstukken |
| Zones — Planten & Grondsoort | 18.800 | Per zone *Grondsoort (plan)* naast *Grondverbetering, uitgevoerd* ("het plan klopt hier dus niet meer"); plantplek en mest met datums; aantallen per soort en bollen |
| Bomen (incl. pH-beheer kornoelje) | 5.900 | Kornoelje: "maat nog te kiezen" en het stappenplan voor meten en zwavel zijn achterhaald (geplant 2026, zure plantplek) |
| Wijnvaten | 2.100 | Recent en schoon |
| Alle planten — beschrijving & links | 16.200 | Grote tabel; overlapt met het Sheet-tabblad *Planten* |
| Jaarkalender | 9.200 | Overlapt met *Planten* (sierwaarde per maand) |
| Aanleg, onderhoud & vogels & bijen | 3.800 | Tips staan ook in de Sheet (*Info*) |
| Onderhoudskalender per plant | 9.100 | Overlapt met het Sheet-tabblad *Regels* |
| Water geven, Mulchen, Schorspad, Verlichting | ±11.000 | Redelijk actueel; schorspad: "of het terras al is aangelegd: onbekend" |
| Planning & stappen | 5.600 | Veel gedane en vervallen stappen (0, 1, 1a, 2, 3, 4, 5, 6, 7a, 13a); de taken staan nu in de Sheet (*Projecttaken*) |
| Reservelijst | 3.700 | De inleiding is één lange historische zin |
| Open punten | 5.000 | Overlapt met de Sheet (*Info*, soort `open_punt`); deels achterhaald |
| Mogelijk vervolgproject: irrigatie | 7.200 | Geparkeerd sinds 22 oktober 2026 |

`docs/projectcontext.md` bevat al een hoofdstuk *Besluiten* met de besluiten per datum. Dat is in feite al een besluitenlog.

## Voorgestelde aanpak

Leg deze keuzes eerst voor aan de eigenaar (aanbeveling tussen haakjes):

1. **Waar komt het besluitenlog?** (a) Het hoofdstuk *Besluiten* in `docs/projectcontext.md` wordt het log, chronologisch, en de geschiedenis uit het plan gaat daarheen. Of (b) een nieuw bestand `tuinplan/besluiten.md`. (Aanbeveling: a, dan staan besluiten op één plek.)
2. **Tabellen die dubbel zijn met de Sheet** (*Alle planten*, *Jaarkalender*, *Onderhoudskalender*): (a) laten staan als leesbare uitleg en alleen ontdoen van datums en historische opmerkingen, of (b) inkorten tot een verwijzing naar de app en de Sheet. (Aanbeveling: a. De eigenaar gebruikt het plan als uitleg, en de app toont het al per plant.)
3. **Grond per zone:** het geplande mengsel (*Grondsoort (plan)*) vervangen door wat er werkelijk ligt plus de aanpak (mulch, niet spitten). Het oude mengsel gaat naar het log. (Aanbeveling: ja.)
4. **Irrigatie:** het vervolgproject (a) onderaan laten staan, of (b) verplaatsen naar `tuinplan/irrigatie.md` met een verwijzing. (Aanbeveling: b; samen met de schets `images/irrigatieconcept_v2.jpg`.)
5. **Planning:** alleen de openstaande stappen houden en voor de details verwijzen naar *Projecttaken* in de Sheet; de gedane en vervallen stappen gaan naar het log. (Aanbeveling: ja.)
6. **Open punten:** gelijk trekken met de Sheet (*Info*, `open_punt`, locatie `achtertuin`). Achterhaalde punten weghalen. Wijzigingen in *Info* alleen na akkoord; daar mag niets verwijderd worden, dus een achterhaald punt krijgt een nieuwe tekst.

### Gewenste opbouw van het plan

1. Kop: titel, één alinea over de vastlegging (Sheet = bron van waarheid), de legenda (levensduur, zonlicht) en de tuinmaten en oppervlaktes.
2. Thema's en zones: per zone de zon, het thema, de grond zoals die nu is, de planten per seizoen, plantplek en mest, en de aantallen.
3. Bomen, met het pH-beheer van de kornoelje als *bijhouden* (wat, wanneer, streefwaarde).
4. Bollen per zone (najaar 2027) en de wijnvaten.
5. Alle planten, de jaarkalender en de onderhoudskalender (zonder historische opmerkingen).
6. Onderhoud: water geven, mulchen, schorspad, tips voor vogels, bijen en klei.
7. Planning: de openstaande stappen.
8. Reservelijst (korte inleiding), open punten, geparkeerd (verlichting; irrigatie of de verwijzing ernaar).

## Stappen

1. Lees `CLAUDE.md`, `docs/projectcontext.md`, `tuinplan/tuinplan.md` en in de Sheet alleen *Leesmij* en *Info* (open punten). Lees *Stand* als je iets over de beplanting tegenkomt dat niet klopt.
2. Leg de keuzes 1–6 voor en wacht op akkoord.
3. Maak eerst het besluitenlog aan, of vul het aan, met alle geschiedenis die uit het plan gaat. Commit.
4. Schoon het plan per hoofdstuk op en commit per één of twee hoofdstukken. Houd alle inhoudelijke regels (aantallen, maanden, bronnen en links, eigen inschattingen gemarkeerd als eigen inschatting).
5. Werk `docs/projectcontext.md` bij (datum en de verwijzingen naar hoofdstukken die verhuisd zijn).
6. Pas eventueel `overdracht/tuin.md` aan als daar naar hoofdstukken wordt verwezen die verhuisd zijn.

## Controle na afloop

- Elk besluit met een datum staat óf nog in het plan (als huidige stand) óf in het log. Loop daarvoor `git diff` per commit na op weggehaalde regels.
- Bronnen en links zijn niet verdwenen. Vergelijk het aantal unieke URL's voor en na: `grep -o 'https\?://[^) ]*' tuinplan/tuinplan.md | sort -u | wc -l`, plus die in het log en in `irrigatie.md`.
- Er staan geen interne verwijzingen meer naar hoofdstukken die niet meer bestaan (zoek op `*Subsidie*`, `zie *` en de hoofdstuktitels).
- Plan en Sheet spreken elkaar niet tegen voor de planten per zone (Beplanting, locatie `achtertuin`, status niet `vervallen`) en de aantallen.
- Er staan geen namen of persoonsgegevens in.
- Als de Sheet is gewijzigd: *Controle* staat op 0.

## Recent vastgelegd (30 november 2026), om rekening mee te houden

- De subsidie is afgerond en het hoofdstuk is uit het plan gehaald. Alleen stap 1a en 13a in de planning verwijzen er nog naar, als gedaan.
- Fasering: alles in voorjaar 2027, ook zone S. Zone S loopt over in A en B (grensplanten: *Sarcococca*, *Helleborus niger*, *Pulmonaria*).
- Vogelschaal en nestkastjes (planning stap 13b, Vogel-tips, de Sheet *Projecttaken* en *Regels*).
- Zone D krijgt water in het eerste jaar; het nieuwe hoofdstuk *Aantallen per soort (koopadvies)* staat boven *Bollen per zone*.
- Optioneel: krokussen in december 2026 bij een vorstvrije week.
