---
title: Claude Design — Complete briefing 1for2 Social Innovation
type: design-briefing
opgesteld: 2026-04-21
status: upload-klaar (claude.ai/design)
doel: input voor design system + prototypes per kanaal (web, social, PPTX, Word, mail, PDF)
auteur: Bas Kousemaker (via Claude)
---

# Claude Design — complete briefing 1for2 Social Innovation

> Upload dit document in claude.ai/design bij "Create a Design System" (of start een prototype-sessie met dit als context). Het bevat alles wat Claude nodig heeft om consistente output te genereren voor web, social, PPTX, Word, e-mail en PDF.

---

## 0. Wie 1for2 is

1for2 Social Innovation is een boutique consultancy (NL + Caribbean) die werkt aan de sociale ontwikkeling van organisaties. Vier vaste mensen, plus Mia (intern social support). Drie kerndisciplines.

**Oprichter / CEO:** Kirsten Heukels (profiling, crisis, vertrouwenspersoon)
**Partner / Commercieel:** Bas Kousemaker (tech-meets-people, Caribbean CoE)

**Tagline (universeel):**
- NL: *Aandacht is ons Ambacht*
- EN: *Attention is our Craft*
- PAP: *Atenshon ta nos Profeshon*

**Domein:** 1for2socialinnovation.com

**Bedrijfsnaam uitgeschreven:** 1for2 Social Innovation (nooit "1For2", "1FOR2", "1 for 2")

---

## 1. Disciplines & entiteiten (dragend voor kleurgebruik)

| Discipline | Juridische entiteit | Primaire kleur | Gebruik |
|---|---|---|---|
| Holding / Overkoepelend | 1for2 Social Innovation Holding | `#45C3D3` (Brand Teal) | Website, homepage, Caribbean |
| Training & Coaching | Training and Coaching by 1for2 | `#B58F23` (gold) | T&C documenten, slides, offertes |
| Confidential Counseling (VP) | — | `#167782` (dark teal) | CC documenten, slides, offertes |
| Profiling, Crisis & Hostage Negotiation | Profiling by 1for2 | `#cd2653` (red) | Profiling documenten, slides, offertes |

**Regel:** disciplinekleuren zijn structureel voor Word & PPT. Voor de website zijn ze uitsluitend *subtiele tints* (lichte sectie-achtergronden), nooit op buttons of headings — daar blijft het altijd Brand Teal `#45C3D3`.

---

## 2. Kleurensysteem

### 2.1 Kadence Global Palette (website — single source of truth)

| Token | Hex | Naam | Primair gebruik |
|---|---|---|---|
| palette1 | `#45C3D3` | Brand Teal | Links, buttons, stats numbers, hero accent, icon backgrounds |
| palette2 | `#1a2a3a` | Donker Hero | CTA-achtergronden, stats-counter bg, footer, hero H1 |
| palette3 | `#404040` | Logo Donker | H1-H3 op lichte achtergrond |
| palette4 | `#333333` | Tekst Body | Body tekst, H4-H5 |
| palette5 | `#555555` | Tekst Sub | Subtitles, meta, H6 |
| palette6 | `#f4f7f8` | Section Grey | Alternating section-achtergrond (relief) |
| palette7 | `#6ec6c8` | Teal Licht | Hover states, lichte accenten |
| palette8 | `#ffffff` | Wit | Witte achtergrond, tekst op donker |
| palette9 | `#167782` | CC Accent | Confidential Counseling service accent |
| palette10 | `#B58F23` | TC Accent | Training & Coaching service accent |
| palette11 | `#cd2653` | Crisis Accent | Crisis & Negotiation service accent |
| palette12 | `#e8f4f5` | CC Tint (10%) | CC light section bg only |
| palette13 | `#fdf7e8` | TC Tint (10%) | TC light section bg only |
| palette14 | `#fceef2` | Crisis Tint (10%) | Crisis light section bg only |
| palette15 | `#2e7d32` | Succes | Success states, confirmation green |

### 2.2 Harde kleurenregels

- **Nooit** hex-waarden hardcoden — altijd palette-token refereren
- **Palette1 (#45C3D3) is de brand-anchor.** Palette7 (#6ec6c8) is lighter derivative, geen vervanger
- **Discipline-accents (palette9-11) nooit op buttons of headings** — alleen als subtiele tint op secties
- **Contrast WCAG AA minimum:**
  - `palette1` op `palette2` (donker) = 4.5:1 — OK voor large-text only (≥ 36pt/bold 24pt), niet voor kleine heading
  - Op palette2-backgrounds: headings/overlines/body = `palette8` (wit). `palette1` gereserveerd voor display-size numbers
- **Verboden combinaties:**
  - Teal tekst op teal achtergrond
  - Lichtgeel (`#fff8e1`) als CTA-button-achtergrond (alleen notice bars)
  - Willekeurige kleuren buiten dit palet

### 2.3 Notice bar uitzondering

Routing/notice-balken op de website altijd `#FFF8E1` (lichtgeel) als achtergrond. Nooit amber, nooit palette-geel.

### 2.4 Omslagpagina-tints (Word/PPTX, 10% opacity van discipline-kleur)

| Discipline | Volle kleur | Omslag-achtergrond |
|---|---|---|
| Training & Coaching | `#B58F23` | `#fdf7e8` |
| Confidential Counseling | `#167782` | `#e8f4f5` |
| Profiling / Crisis | `#cd2653` | `#fceef2` |
| Holding / Overkoepelend | `#45C3D3` | `#edf9fa` |

---

## 3. Typografie

### 3.1 Word & PowerPoint — Verdana (enige toegestane font)

| Rol | Word | PowerPoint |
|---|---|---|
| Documenttitel / Presentatietitel | Verdana Bold 24-28pt | Verdana Bold 32-40pt |
| Kop 1 / Diatitel | Verdana Bold 18pt | Verdana Bold 22-24pt |
| Kop 2 | Verdana Bold 14pt | Verdana Bold 18pt |
| Kop 3 | Verdana Regular 12pt | — |
| Body | Verdana Regular 11pt | Verdana Regular 14-16pt |
| Tabel | Verdana Regular 10pt | Verdana Regular 12-14pt |
| Bijschrift / footer | Verdana Regular 9pt | Verdana Regular 11-12pt |
| Citaat | Verdana Italic 11pt | Verdana Italic 16-18pt |

Word regelhoogte 1.15. PowerPoint 1.2-1.3.

### 3.2 Website — Inter

| Element | Grootte | Weight | Line-height | Kleur |
|---|---|---|---|---|
| Body | 16px | 400 | 1.75 | palette4 |
| H1 | 32px | 700 | 1.5 | palette3 |
| H2 | 28px | 700 | 1.5 | palette3 |
| H3 | 24px | 700 | 1.5 | palette3 |
| H4 | 22px | 700 | 1.5 | palette4 |
| H5 | 20px | 700 | 1.5 | palette4 |
| H6 | 18px | 700 | 1.5 | palette5 |
| Links | inherit | — | — | palette1 (hover: palette2) |

Font-stack: `"Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif`

### 3.3 Typografie-regels universeel

- **Sentence case** voor alle headings en titels (nooit Title Case)
- **Geen ALL CAPS** in lopende tekst of koppen langer dan 5 woorden
- **Koppelteken in samenstellingen:** "BrainCompass-specialist", niet "BrainCompass Specialist"
- **Na dubbele punt: kleine letter** tenzij eigennaam volgt
- **Getallen t/m twaalf voluit** (behalve statistieken). Direct aan getal vast: "24+ jaar", "4.6/5"

---

## 4. Schrijfstijl & taal

### 4.1 Overkoepelende toon
Warm, direct, zelfverzekerd, menselijk. Vakinhoudelijk maar toegankelijk. Nooit arrogant of afstandelijk. Geen corporate jargon. Geen buzzwords.

### 4.2 Harde regels
- **Nooit beginnen met 'ik'** — ook niet in e-mail of LinkedIn posts
- **Geen em-dashes (—) in NL-tekst.** Gebruik komma, dubbele punt, puntkomma of haakjes. In EN-tekst max 1 per paragraaf
- **Verboden stijlfiguur:** "het is niet X, maar Y" — schrap altijd
- **Geen privacyschendende content** — VP-cases, klantintakes, mediation nooit in publieke artefacten

### 4.3 Merk-termen (consistent EN-NL)

| Nederlands | Engels | Papiamento |
|---|---|---|
| Vertrouwenspersoon (VP) | Confidential Counselor (CC) | Persona di Konfiansa |
| Klokkenluider | Whistleblower | Klokkenluider (behouden) |
| Gijzelingsonderhandeling | Hostage negotiation | — |
| BrainCompass | BrainCompass | BrainCompass |
| 1for2 Social Innovation | (idem) | (idem) |
| Aandacht is ons Ambacht | Attention is our Craft | Atenshon ta nos Profeshon |

### 4.4 Twee persoonlijke stemmen op social

**Bas Kousemaker — LinkedIn**
- Tech-meets-people perspectief
- Business development, innovatie, partnerships
- Executive MBA geeft strategisch kader
- Energiek, verbindend, nieuwsgierig
- Deelt inzichten over leiderschap, technologie, organisatieontwikkeling

**Kirsten Heukels — LinkedIn**
- Expert authority in profiling, onderhandeling, psychologische veiligheid
- 25+ jaar ervaring als onderbouwing
- Kalm, deskundig, empathisch
- Case-gebaseerd (altijd geanonimiseerd)
- Deelt vakinhoudelijke inzichten, geen zelfpromotie

---

## 5. Logo & merk-teken

### 5.1 Logo
- Woordmerk + figuur (1 persoon boven 2, verwijzing naar mediation-oorsprong)
- Blok "1" = donkergrijs (`#404040`), blok "2" = disciplinekleur (per context)
- Dit **twee-vakjes-motief** keert terug in footers, slides, documenten

### 5.2 Logo-varianten per discipline
Elke discipline heeft een eigen logo-variant met ondertitel. Gebruik de juiste variant per document/deck.

### 5.3 Logo-regels
- Minimale witruimte: 20 px rondom
- Nooit op drukke achtergrond zonder wit veld
- Geen vervorming, geen recolor, geen schaduwen

---

## 6. Per-kanaal design-specs

### 6.1 Website (1for2socialinnovation.com)

**Tech:** WordPress + Kadence (Blocks + Theme). Polylang voor meertaligheid (NL/EN/PAP). Elementor wordt uitgefaseerd.

**Bouwprincipe:** altijd een Kadence Design Library pattern als startpunt nemen. Nooit custom block-markup schrijven. Recolour + content-customisatie, niet rebuilden.

**Sectie-patronen die terugkeren op vrijwel elke pagina:**

1. **Hero**
   - Achtergrond palette2 (#1a2a3a) of palette1 (#45C3D3)
   - Titel wit, 32-48px, Inter 700
   - Subtitel lichter
   - Primaire CTA: button met palette1-achtergrond, witte tekst
   - Evt. foto rechts (50/50 layout) — standaard op team-pagina's

2. **Notice bar** (alleen wanneer urgent iets te melden)
   - Achtergrond `#FFF8E1`
   - Tekst donker
   - Max 1 zin + link

3. **Content section (licht)**
   - Achtergrond palette6 of wit
   - Tekst palette4

4. **Pillar cards / numbered steps**
   - Ring-cards met nummer
   - Icoon in palette1 cirkel
   - Kop palette3, body palette4

5. **Stats Counter**
   - Background palette2 full-width
   - Overline/heading wit (palette8) — nooit palette1 (te weinig contrast, zie contrast-regel §2.2)
   - Grote getallen in palette1 48-56pt
   - Subtitle-tekst wit
   - 4 kolommen centred

6. **Testimonial**
   - Kadence testimonials block
   - Quote icon palette1
   - Italic tekst
   - Divider, naam + rol

7. **Logo Bar (track record)**
   - Kadence advancedgallery
   - Witte of palette6 achtergrond
   - Klantlogo's in grid/carousel
   - Neutrale hoogte (geen hoogte-variatie per logo)

8. **CTA Section (afsluiting)**
   - Background palette2 of palette1 full-width
   - Korte tekst, primaire button, evt. secundaire tekstlink
   - Altijd de laatste sectie op iedere pagina

### 6.2 PowerPoint

**Formaat:** 16:9 breedbeeld (33,87 × 19,05 cm)
**Achtergrond:** wit `#ffffff`
**Marges:** 2,5 cm links (na zijbalk), 1,5 cm rechts, 1,5 cm boven/onder
**Font:** uitsluitend Verdana

**Vaste elementen:**
- **Linkerzijbalk:** groot gekleurd vlak linksboven (disciplinekleur, ~22% breedte, 25% hoogte) + twee kleinere vlakken linksonder
- **Rechterstrip:** smal donkergrijs tabje aan rechterkant (~1% breedte)
- **Footer:** twee kleine vakjes (`#404040` + disciplinekleur) + tekst: *(c) [jaar] [Entiteit] [adres] [telefoon]*, Verdana Regular 8-9pt, `#555555`

**Dia-types:**
1. *Titeldia* — wit, zijbalk, logo gecentreerd, discipline-ondertitel, datum linksonder
2. *Inhoudsdia* — wit, zijbalk, diatitel Verdana Bold 22-24pt `#404040`, max 5 bullets
3. *Sectieheader* — volledig gevuld met disciplinekleur, nummer 48pt `#404040`, titel 28-32pt wit
4. *Twee-koloms* — 50/50, 1 cm tussenruimte
5. *Citaat* — groot aanhalingsteken in disciplinekleur, Verdana Italic 16-18pt
6. *Data/statistieken* — donkere achtergrond `#404040`, getal in disciplinekleur 48-56pt, max 3 stats
7. *Afsluitdia* — identiek aan titeldia, optioneel "Vragen?" + contactgegevens

**Tabel in PPT:** koptekst disciplinekleur bg + wit tekst Verdana Bold 12pt. Rijen afwisselend disciplinetint (10%) en wit. Rand disciplinekleur 0.5pt.

**Verboden in PPT:** andere fonts dan Verdana, disciplinekleuren mixen in één deck, meer dan 5 bullets per slide, tekst < 11pt, ALL CAPS in lopende tekst, letter-voor-letter animaties.

### 6.3 Word

**Paginaopmaak:** A4 staand. Marges 2,5 cm links, 2,0 cm rechts, 2,0 cm boven, 2,5 cm onder.
**Font:** uitsluitend Verdana.

**Vaste elementen:**
- **Rechterbalk:** verticale gekleurde balk rechts, disciplinekleur, ca. 8pt breed, volle hoogte
- **Footer:** twee kleine vakjes (`#404040` + disciplinekleur) + paginanummer rechtsonder "P. X", Verdana Regular 9pt
- **Header:** twee regels metadata (Onderwerp + Referentie), Verdana Regular 8-9pt `#666666`

**Omslagpagina:**
- Achtergrond lichte disciplinetint (10%)
- Hoekhaakjes (L-vorm linksboven + spiegel rechtsonder, disciplinekleur, 3pt)
- Subtitel/thema: Verdana Regular 11pt, disciplinekleur, ca. 35% hoogte
- Documenttitel: Verdana Bold 20-24pt, disciplinekleur
- Auteur + entiteit: rechts uitgelijnd, ca. 80% hoogte
- Geen header/footer/rechterbalk op omslag

**Tabellen:** koptekst disciplinekleur bg + wit Verdana Bold 10pt. Rijen afwisselend disciplinetint (10%) en wit. Rand `#cccccc` 0.5pt. Padding 4pt.

**Citaatblok:** border-left 3pt solid disciplinekleur. Verdana Italic 11pt `#555555`. Inspringen 1,5 cm.

**Verboden in Word:** andere fonts dan Verdana, disciplinekleuren mixen in één document, tekst < 9pt, ALL CAPS in koppen > 5 woorden.

### 6.4 Social media

**Kanalen:** LinkedIn (primair voor Bas + Kirsten), Instagram (ondersteunend via Mia).

**Visuele templates die we willen (te ontwerpen door Claude Design):**
1. **LinkedIn banner** (1584 × 396 px) — per profiel (Bas, Kirsten, bedrijfs-page) en per campagne
2. **LinkedIn post-image** (1200 × 628 px) — landscape voor quote-posts, insights, Webinar Wednesday
3. **LinkedIn carousel** (1080 × 1080 px, 5-10 slides) — voor educational content
4. **Profielfoto-frame** — subtle teal accent rond headshot
5. **Instagram card** (1080 × 1080 px) — zelfde stijl als LinkedIn 1:1
6. **Webinar banner** (1920 × 1080 px) — voor aankondigingen

**Tone per stem:** zie §4.4.

**Hashtag-strategie:**
- Max 3-5 per post
- Mix breed (#leiderschap #coaching) + niche (#vertrouwenspersoon #profiling)
- Kernhashtags: `#1for2` `#AttentionIsOurCraft` `#psychologischeveiligheid` `#profiling` `#coaching` `#vertrouwenspersoon` `#leiderschap` `#BrainCompass`

**Content-structuur (post):**
1. Hook (eerste zin trekt aandacht, geen clickbait)
2. Inzicht (de kern)
3. Context (kort voorbeeld of onderbouwing)
4. CTA of reflectievraag

### 6.5 E-mail

**Handtekening-template (persoonlijk):**

```
Hartelijke groet, / Warm Regards,
[Naam], [Titel] (he/him of she/her)
___________________________________________________
Confidential Counseling | Profiling, Crisis- and Hostage Negotiation | Training & Coaching

Kratonkade 114
3024 ES Rotterdam
The Netherlands

Mobile: +31(0)6xx xxxxxx
Email: xx@1for2.nl

Registered and certified External Confidential Counselor
___________________________________________________
```

**Regels:**
- Nederlands tenzij anders gevraagd
- Bondig, warm, direct
- Nooit beginnen met 'ik'
- Geen em-dashes in NL

### 6.6 PDF / Whitepapers / brochures

**Formaat:** A4 staand tenzij anders gewenst.
**Cover:** omslagpagina-stijl zoals §6.3 Word.
**Inhoud:** Verdana, zelfde typografie als Word.
**Grafische elementen:** zelfde tweevakjes-motief in footer.

**Specifiek voor whitepapers (bv. "De zachte kant van bedrijfsoverdracht"):**
- Cover met groot beeld + titel in disciplinekleur
- Inhoudsopgave in oranje-hint tabel (als TC-whitepaper)
- Hoofdstuk-sectieheaders in disciplinekleur

### 6.7 Offertes / proposals

Word-basis (zie §6.3). Altijd:
- Omslagpagina met klantnaam + onderwerp + datum
- Inhoudsopgave
- Tabel met scope, duur, tarief (discipline-tabel-stijl)
- Standaard T&C-referentie (link naar 1for2socialinnovation.com/terms)
- Handtekening-blok

---

## 7. Afbeeldingen & toegankelijkheid

**Kwaliteit:**
- Web: 72 DPI, max 200 KB, WebP-voorkeur
- Print/presentatie: min 150 DPI, PNG of JPG
- Stijl: professioneel, menselijk, koel/teal sfeer, geen stockfoto-cliches

**Toegankelijkheid (WCAG 2.1 AA):**
- Contrast minimaal 4.5:1 (kleine tekst), 3:1 (grote tekst)
- Alle afbeeldingen met alt-tekst
- Minimale klikbaarheid: 44 × 44 px
- Website teal (`#6ec6c8`) nooit als body-tekst op wit (contrast ~2.5:1)

---

## 8. Wat we van Claude Design willen (output-types)

**Prioriteit 1 — Design System**
Genereer een herbruikbaar design system object (tokens, componenten, patterns) dat Claude Design in vervolgsessies kan hergebruiken. Alle specs uit deze briefing zijn input.

**Prioriteit 2 — Website pattern-prototypes**
1. Team-persoonpagina (hero met foto rechts, accreditaties + bio-kolommen, CTA-strip, previous/next navigatie) — basis: Kirsten Heukels NL + EN
2. Team-indexpagina (grid met 4 uitgebreide kaarten + 4 compacte LinkedIn-linkjes)
3. Dienstpagina (VP / Profiling / T&C) volgens sectie-patronen §6.1

**Prioriteit 3 — Whitepaper cover**
"De zachte kant van bedrijfsoverdracht" (Training & Coaching discipline, kleuren TC + tint).

**Prioriteit 4 — Channel partner 1-pagers**
A4 voor Grant Thornton, Baker Tilly, BDO — elk met 1for2-brand + partner-brand naast elkaar.

**Prioriteit 5 — Social visuals (na onboarding Mia)**
- Webinar banners (1920x1080, 1584x396)
- Carousel cards (1080x1080)
- Profielfoto-frames

**Prioriteit 6 — PPTX slide-masters**
Per discipline (Holding, CC, T&C, Profiling) een slide-master conform §6.2.

**Prioriteit 7 — Word templates**
- Offerte-template (standaard)
- Rapport-template (CC-jaarverslag, training-evaluatie)
- Proposal-template (lange vorm)

---

## 9. Voorbeelden & referentiemateriaal

**Publieke pagina's (huidige stijl — behouden als look-and-feel referentie):**
- Homepage: https://1for2socialinnovation.com/
- Team: https://1for2socialinnovation.com/about/team/ en /nl/ons-team/
- Team-persoon: https://1for2socialinnovation.com/nl/ons-team/kirstenheukels/
- Diensten-hub: https://1for2socialinnovation.com/services/ en /nl/diensten/

**Live preview van Kadence pattern-kandidaten** (team-werk):
https://test.1for2socialinnovation.com/patterns-preview-team/

**Bronnen lokaal:**
- DESIGN.md: `~/Documents/1for2-website-rebuild/DESIGN.md` (website design system)
- Master deck (readonly, alleen referentie): PPTX in Content Bibliotheek
- Content Kalender 2026: `~/Documents/1for2-website-rebuild/2026-04-19_Content-Kalender-2026.md`

---

## 10. Do's en Don'ts samenvatting

| Do | Don't |
|---|---|
| Anchor alles aan palette1 `#45C3D3` | Hex-waarden hardcoden buiten de palette |
| Verdana voor Word/PPTX, Inter voor web | Calibri / Arial / andere fonts gebruiken |
| Sentence case in koppen | Title Case in koppen |
| Komma/dubbele punt als pauze in NL | Em-dashes in NL |
| 1 discipline-kleur per document | Disciplinekleuren door elkaar |
| Kadence patterns als basis | Custom block-markup schrijven |
| Tweevakjes-motief (#404040 + discipline) in footer | Andere footer-grafiek |
| Alt-text op elke afbeelding | Decoratieve images zonder alt |
| Max 3-5 hashtags per social post | Trending hashtags buiten merkcontext |
| NL als default taal | Beginnen met 'ik' |

---

## 11. Proceslus met Claude Design

1. **Bas opent** claude.ai/design en kiest *Create a Design System* → uploadt dit document als context
2. **Claude genereert** Design System v1 (tokens, componenten, patterns) — eerste iteratie
3. **Bas itereert**: per deliverable (website-pages, PPTX, Word, social) een aparte sessie starten die het Design System als basis gebruikt
4. **Exporteer** outputs (PNG/PDF/SVG waar mogelijk) en koppel terug naar:
   - Website: Kadence patterns / Kadence Global Palette
   - PPTX: master-deck updates (nooit `MASTER PRESENTATION.pptx` zelf — die is readonly; altijd nieuwe versie)
   - Word: templates in `~/Library/Mobile Documents/com~apple~CloudDocs/1for2 Social Innovation/Marketing/Templates/`
   - Social: beeldbank voor Mia
5. **Eindresultaat** = versie-gelabeld en teruggekoppeld naar DESIGN.md als evolutie

---

## 12. Wat deze briefing niet is

- Geen marketingplan (zie DIGITAL-GROWTH-CONTEXT.md)
- Geen volledige dienstencatalogus (zie 1for2-diensten skill)
- Geen content-kalender (zie Content Kalender 2026)
- Geen strategische groei-roadmap (zie WEBSITE-ARCHITECTUUR-2026.md)

Dit document stuurt uitsluitend op **hoe dingen eruit zien en hoe wordt gecommuniceerd**, op een manier die via claude.ai/design reproduceerbaar is.
