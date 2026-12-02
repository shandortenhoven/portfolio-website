# Update december 2026: titel, CV, leesbaarheid, Gus en het menu

Nieuw in deze versie:

- Nieuwe titel overal: "Product designer · UX/UI and brand". In de menubalk van elke pagina, de paginatitel en beschrijving (ook wat Google en LinkedIn tonen), de splash, de contactpagina en de eerste zin van About.
- Nieuw CV in `files/CV-Shandor-ten-Hoven.pdf`: dezelfde titel, de eerste zin van je profiel aangepast, en bij Clink Hostels een regel over het jaarbudget, de forecast en de P&L-meetings. De jaartallen staan nu in hetzelfde lettertype als de rest.
- Kleine tekst is beter leesbaar: labels, hints en "Supervised by Gus" groeien mee met het scherm (minimaal 14 px).
- Gus verschijnt rechtsonder als rondje met een hondensnoepje, zodra je voorbij de splash scrolt. Hij zegt hallo en "Get in touch" opent je e-mail. Hij verdwijnt bij de footer en in het menu.
- Mobiel menu: het paneel schuift van boven in en duwt de pagina mee omlaag.
- Desktop menubalk: een blauwe lijn onder de sectie waar je bent, Contact als knop, een pijltje bij CV (download), en op case-pagina's de titel van het project in het midden met een leesvoortgang onderaan. Tussen 861 en 1000 px breed valt de titel in het midden weg, zodat de links ruimte houden.
- Versienummer van CSS en JavaScript is `?v=20261202d` in alle pagina's.

Ruim ook de dubbele bestanden op die de Finder heeft gemaakt: `index 2.html`, `moodstream 2.html`, `robots 2.txt` en `LEESMIJ-UPLOADEN 2.md`. Die horen niet op de site en zitten niet in deze zip.

Met GitHub Desktop: kopieer de inhoud van deze map over je lokale `portfolio-website`-map (branch `gh-pages`), controleer de wijzigingen, commit en klik op "Push origin".

---

# Update december 2026: Footnote Coffee

Nieuw in deze versie:

- Een nieuwe case `footnote.html`: Footnote Coffee, brand identity, gemarkeerd als lopend project. Met het onderzoek (metingen van de live site, de concurrentie), vijf ontwerpkeuzes, het logo met en zonder tekst, beide richtingen op desktop en op de telefoon, en wat nog open staat.
- Footnote staat als tweede in Selected work, na Expert. Dezelfde interface: titel, korte beschrijving, beeld rechts, video, en "Where it started" toont de huidige website.
- Beelden in `img/footnote/`, plus `img/projects/footnote_a.webp` en `footnote_b.webp`, `img/loops/footnote.mp4/.webm/.webp` en `img/og/og-footnote.jpg`.
- "Next project" volgt de volgorde van de lijst: Expert → Footnote → MoodStream → Energy Check → Kubo → Expert. Daarvoor zijn `expert.html` en `footnote.html` aangepast.
- `css/style.css`: de Selected work-lijst heeft ruimte voor vijf titels (een stap extra scrollen).
- `js/scripts.js`: Footnote telt mee als case (paginaovergang, menu).
- De splash en het menu zeggen nu "5 cases, 4 studies"; `sitemap.xml` heeft de nieuwe pagina.
- Versienummer van CSS en JavaScript is `?v=20261202` in alle pagina's, zodat browsers de nieuwe versie laden.

Met GitHub Desktop: kopieer de inhoud van deze map over je lokale `portfolio-website`-map (branch `gh-pages`), controleer de wijzigingen, commit en klik op "Push origin". Via de website: "Add file" > "Upload files" in de branch `gh-pages` en sleep de inhoud van deze map erin.

---

# Update november 2026: Studies

Nieuw in deze versie:

- Een sectie **Studies** op de homepage, onder Selected work: Anatomy of Japan, Film Twin, Aesop en A little company. Selected work zelf is niet veranderd.
- Vier nieuwe pagina's: `anatomy-of-japan.html`, `film-twin.html`, `aesop.html`, `a-little-company.html`.
- Beelden in `img/studies/`, gemaakt uit je eigen prototypes.
- De splash zegt nu "4 cases, 4 studies"; `sitemap.xml` heeft de vier nieuwe pagina's.
- Korte video's (MP4 en WebM, met een stilstaand beeld als poster) naast de Studies-lijst en bij "The idea" op elke studiepagina. Met verminderde beweging of databesparing blijft het stilstaande beeld staan.
- Minder ruimte tussen Selected work en Studies, en een link "4 studies below" bovenaan Selected work.
- Versienummer van CSS en JavaScript is `?v=20261115`, zodat browsers de nieuwe versie laden.

Met GitHub Desktop: kopieer de inhoud van deze map over je lokale `portfolio-website`-map (branch `gh-pages`), controleer de wijzigingen in GitHub Desktop, commit en klik op "Push origin".

---

# Portfolio live zetten op GitHub Pages

Deze map is de complete website: homepage, vier case studies, een 404-pagina en alle beelden, lettertypes, CSS en JavaScript. Er is geen build-stap nodig.

## Wat er in de map zit

- `index.html` – homepage (splash, projectindex in volgorde Expert, MoodStream, Energy Check, Kubo, about, contact)
- `moodstream.html`, `energycheck.html`, `kubo.html`, `expert.html` – de case studies
- `anatomy-of-japan.html`, `film-twin.html`, `aesop.html`, `a-little-company.html` – de studies
- `404.html` – foutpagina in dezelfde stijl
- `css/style.css` – alle opmaak
- `js/scripts.js` – alle beweging en interactie
- `css/fonts/` – Mona Sans en de lettertypes voor de naam (zelf gehost, niets van Google)
- `img/` – alle beelden als WebP, animaties als MP4, deelafbeeldingen in `og/`, Gus in `gus/`
- `files/` – je cv als PDF
- `favicon.svg`, `apple-touch-icon.png`, `sitemap.xml`, `robots.txt`, `.nojekyll`

## Stap 1: maak eerst een backup van je huidige site

1. Ga naar github.com/shandortenhoven/portfolio-website.
2. Klik op de branch-knop (er staat `main` of `gh-pages`), kies `gh-pages`.
3. Typ in hetzelfde menu `old-site` en klik op "Create branch old-site from gh-pages".

Je oude site staat nu veilig in de branch `old-site`.

## Stap 2: zet de nieuwe bestanden in `gh-pages`

**Via de website (makkelijkst):**
1. Zorg dat je in de branch `gh-pages` zit.
2. Klik op "Add file" en dan "Upload files".
3. Sleep de **inhoud** van deze map erin (dus `index.html`, `img`, enzovoort, niet de map zelf). Het verborgen bestand `.nojekyll` mag je overslaan als je het niet ziet.
4. Schrijf onderaan een korte beschrijving, bijvoorbeeld "Nieuwe portfolio", en klik op "Commit changes".

Bestaande bestanden met dezelfde naam worden overschreven.

**Via git (als je dat liever doet):**
```
git clone https://github.com/shandortenhoven/portfolio-website.git
cd portfolio-website
git checkout gh-pages
# kopieer de inhoud van deze map hierheen
git add -A
git commit -m "Nieuwe portfolio"
git push
```

## Stap 3: controleren

Na een of twee minuten staat de site op https://shandortenhoven.github.io/portfolio-website/
Controleer onder Settings, Pages dat de bron op de branch `gh-pages` (map `/root`) staat.

Loop daarna even na:
- de homepage op je telefoon en op desktop
- alle vier de case studies en de knop "Next project"
- de cv-download en de e-mailknop
- een niet-bestaande pagina, bijvoorbeeld `/portfolio-website/test`, voor de 404

## Goed om te weten

- **Eigen domein later:** de 404-pagina gebruikt `<base href="/portfolio-website/">`. Koppel je een eigen domein, verander dat dan in `<base href="/">`, en pas de adressen in `sitemap.xml`, `robots.txt` en de `og:`-regels bovenin de HTML-bestanden aan.
- **Overgangen tussen pagina's:** het projectbeeld dat uitgroeit tot de case-cover werkt in Chrome, Edge en Safari 18.2+. Andere browsers openen de pagina gewoon normaal.
- **Reduce motion:** staat "beweging verminderen" aan op het apparaat, dan staat alles stil en is de splash gewoon het eerste scherm.

## Gus (easter eggs)

Gus woont op elke pagina, verstopt:

- **Colofon:** onderaan elke pagina staat "Supervised by Gus". Klik op "Gus" en hij klimt uit de lijn erboven (op de telefoon kijkt hij er alleen overheen).
- **Typen:** typ `gus` op een willekeurige pagina en hij komt omhoog uit de onderrand van het scherm.
- **Aaien:** klik op Gus voor een boop. Na een paar boops gaat hij terug. Escape of nog een keer op "Gus" klikken stuurt hem ook weg.
- **404:** op de foutpagina zit hij er standaard ("Gus denies everything.").
- **Console:** wie de ontwikkelaarstools opent, krijgt een hint.

Zijn zinnetjes pas je aan bovenin het Gus-blok in `js/scripts.js` (`const GUS`). De tekening zelf is `img/gus/gus.svg`.

Bij deze update veranderd: alle `.html`-bestanden, `css/style.css`, `js/scripts.js`, plus het nieuwe bestand `img/gus/gus.svg`. De versie achter css/js is `?v=20261019`, zodat browsers de nieuwe versie ophalen.

## Deze update (23 oktober 2026)

Alleen tekst en je cv, geen opmaak of beweging.

- **Homepage:** "nearly ten years in hospitality" (ook in de deeltekst voor links), het hospitality-label, de Kubo-regel, "Hospitality taught me to notice where people get stuck." en de About-tekst over je achtergrond, freelancewerk en frontend basics.
- **Cases:** voorzichtiger claims. Hypotheses als mogelijkheid, concurrenten afgebakend tot de zeven die je bekeek, overal "EC mark", Kubo-kaarten met Problem, Decision en Design, en eerlijkere reflecties.
- **MoodStream:** je rolregel en een alinea over Figma Make als prototypingtool.
- **Cv:** `files/CV-Shandor-ten-Hoven.pdf` is vervangen door de nieuwe versie, met de werkervaring in bullets.

Veranderd: `index.html`, `expert.html`, `moodstream.html`, `energycheck.html`, `kubo.html` en `files/CV-Shandor-ten-Hoven.pdf`. CSS en JavaScript zijn niet veranderd, dus de versie achter css/js blijft `?v=20261019b`.

Met GitHub Desktop: kopieer deze bestanden over je lokale map heen, controleer in GitHub Desktop dat alleen deze zes bestanden en deze LEESMIJ veranderd zijn, schrijf een korte beschrijving zoals "Tekst en cv" en klik op "Commit to gh-pages" en daarna "Push origin".

## Deze update (28 oktober 2026): MoodStream versie 2

De MoodStream-case is herschreven rond versie 2, als voorlopig eindontwerp. Versie 1 staat er nog in, als het begin.

- **Case-pagina (`moodstream.html`):** nieuwe opbouw: waarom je terugging, versie 1, versie 1 naast versie 2 (schuifregelaar), de zes tempo's, wat je uit versie 1 hield, de flow in vier stappen, "Tune Calm to you", type en kleur met het nieuwe design system, mobiel, werken met AI en wat je hierna zou testen.
- **Homepage:** het MoodStream-blok laat versie 2 zien (nieuwe loop). "Where it started" toont nog steeds versie 1. Ook de regel onder de titel en je rol zijn bijgewerkt.
- **Beelden:** nieuwe cover (`img/projects/mood_a.webp`, ook gebruikt als "Next project" op de Expert-pagina), nieuwe deelafbeelding (`img/og/og-mood.jpg`) en een nieuwe map `img/Moodstream` met alleen de beelden en video's van versie 2 en de opnieuw gerenderde schermen van versie 1.
- **CSS:** twee kleine regels onderaan `css/style.css` (ruimte onder kopjes in de flow en de lijstjes). `moodstream.html` laadt `?v=20261028`, de andere pagina's houden `?v=20261019b`.

Veranderd: `index.html`, `moodstream.html`, `expert.html`, `css/style.css`, `img/loops/mood.mp4`, `img/loops/mood.webm`, `img/loops/mood.webp`, `img/projects/mood_a.webp`, `img/og/og-mood.jpg` en de map `img/Moodstream`.

Met GitHub Desktop:
1. Verwijder in je lokale map eerst de hele map `img/Moodstream` (de oude beelden van versie 1 worden niet meer gebruikt).
2. Kopieer de inhoud van deze update over je lokale map heen.
3. Controleer in GitHub Desktop dat alleen bovenstaande bestanden veranderd zijn, en dat er in `img/Moodstream` oude bestanden verwijderd en nieuwe toegevoegd zijn.
4. Schrijf een korte beschrijving zoals "MoodStream versie 2" en klik op "Commit to gh-pages" en daarna "Push origin".
