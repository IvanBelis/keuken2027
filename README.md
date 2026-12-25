# Keukenverbouwing 2027 — Details & Afwerking

Deze repository gebruiken we om concrete **details, hoekjes en afwerkingskeuzes** voor de keukenverbouwing 2027 uit te werken. Het grote verschil met het project `../berging2027` is dat het **hoofdontwerp van de keuken al vastligt** (Augustijns Keukens & Interieur, referentie `261401 – Belis Ivan`); hier werken we de zones rond en buiten het eigenlijke keukenblok uit.

## Informatie & bestanden

- [Stijlbeschrijving Augustijns (`design_augustijns.md`)](design_augustijns.md) — kleuren, materialen, vormentaal en herbruikbare prompt-bouwsteen.
- [Instructies voor AI-agents (`AGENTS.md`)](AGENTS.md) — werkafspraken, EXIF-regels en publicatierichtlijnen.
- [Goedgekeurd keukenontwerp (`design_augustijns.jpg`)](design_augustijns.jpg) — originele referentiefoto.
- [Bronfoto's van de hoeken (`hoeken/`)](hoeken/) — onbewerkte opnamen van Hoek 1 en Hoek 2.
- [Detailfiches opdracht 1 (`docs/hoeken/voorstellen.md`)](docs/hoeken/voorstellen.md) — uitgebreide uitwerking van alle 4 voorstellen.
- [Interactieve HTML-overzichtspagina (`docs/index.html`)](docs/index.html) — vergelijk voor & na per hoek met lightbox.

## Vaste bouwkundige uitgangspunten

Bij de uitwerking van details in de keuken houden we standaard rekening met:

- **Blijft behouden:** bestaande grijze vloertegels (+ plint), donkerhouten buitendeur/raamkozijnen en witte deurlijsten.
- **Mag aangepast worden:** muurkleuren, raamdecoratie (verticale lamellen), aanpak van de radiator (ombouw of designradiator) en verdere aankleding/verlichting.
- **Stijlrichting:** mag aansluiten bij het warme Augustijns-ontwerp ([design_augustijns.md](design_augustijns.md)), maar bewuste complementaire alternatieven zijn eveneens welkom.

## Publicatie op GitHub Pages

De resultaten (HTML-overzichtspagina en foto-impressies) worden voorbereid om te publiceren via **GitHub Pages**.

- **Repository:** `https://github.com/IvanBelis/keuken2027`
- **Doel-URL (na publicatie):** `https://ivanbelis.github.io/keuken2027/`
- **Publicatiemap:** `docs/` (met `docs/index.html` als startpagina en alle gebruikte afbeeldingen/subpagina's in `docs/`).

> **Belangrijk:** Er wordt **niet** automatisch gepusht of gepubliceerd. Publicatie gebeurt **enkel** op expliciete opdracht van de gebruiker.

### Stappen om te publiceren (wanneer opdracht wordt gegeven)

1. Zorg dat de gegenereerde HTML-pagina (`docs/index.html`) en bijbehorende afbeeldingen/bestanden klaarstaan in de map `docs/` (enkel relatieve paden).
2. Commit en push de wijzigingen naar branch `main`:
   ```powershell
   git add .
   git commit -m "Update ontwerpvoorstellen keuken2027"
   git push -u origin main
   ```
3. Activeer GitHub Pages eenmalig op branch `main` met map `/docs`:
   - Via GitHub webinterface: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/docs` → Save**.
   - Of via GitHub CLI:
     ```powershell
     gh api repos/IvanBelis/keuken2027/pages -X POST -f source[branch]=main -f source[path]=/docs
     ```
4. Na enkele ogenblikken is de pagina beschikbaar op `https://ivanbelis.github.io/keuken2027/`.

## Opdracht 1 — Hoeken verfraaien (`hoeken/`)

Voor elke gefotografeerde hoek zijn **3 voorstellen** uitgewerkt (in totaal 6 voorstellen, waaronder telkens één in de stijl van Augustijns en twee complementaire alternatieven), met een fotorealistische impressie gebaseerd op de echte foto.

### Hoek 1 — Radiatorhoek bij buitendeur (`hoeken/20261225_115631.jpg`)
- **Uitgangspunt:** Radiator blijft functioneel behouden, maar mag netjes weggewerkt worden (ombouw) of vervangen worden door een designradiator.
- **Voorstel 1A — Augustijns Warmte-nis:** Warme kasjmier/zandbeige muren, maatwerk radiatorombouw in verticaal gerookt eik/notelaar met afgeronde hoek en travertijn bovenblad, matzwart 3-voudig schakelaarraam, zwevend houten plankje met indirect `2700K` licht en ronde zwart-gouden klok.
- **Voorstel 1B — Architecturale Designradiator & Salie-contrast:** Minerale greige-taupe kalkverf in de nis met olijfgrijs/salie op de linkermuur (rechterzijde foto), slanke verticale matzwarte designradiator met bronzen beugel zonder zichtbare buizen, matzwart schakelaarraam, minimalistische klok en zwart-bronzen wandlampje met strijklicht.
- **Voorstel 1C — Toon-op-toon Zand & Spiegel-nis:** Rustige matte zand-/leemkleurige muren, vlakke verticale designradiator toon-op-toon in mat zand/kasjmier met bronzen beugel en verborgen leidingen, smal travertijn/eiken sleutelplankje met bronzen haakjes en ronde bronzen spiegel met indirecte `2700K` backlight.

### Hoek 2 — Planten- & prikbordhoek bij schuifraam (`hoeken/20261225_115640.jpg`)
- **Uitgangspunt:** Stijlvol alternatief voor prikbord en kalender én plek voor planten/decoratie behouden.
- **Voorstel 2A — Augustijns Familie- & Groenhoek:** Luchtige zandbeige linnen inbetween-gordijnen i.p.v. lamellen, warm kasjmier/zandbeige muur, maatwerk prik-/magneetpaneel in zandkleurig vilt met donkerhouten kader, zwevend houten plankje met `2700K` LED-strip boven de schakelaar, en twee matte travertijn bloempotten op donkerhouten standaardjes.
- **Voorstel 2B — Botanisch Akupanel & Zwart-Stalen Notitiehoek:** Warme zand/greige vouwgordijnen, kamerhoog verticaal gerookt eik akupanel op donker vilt, matzwart stalen magneetbord met smal opbergricheltje, sculpturale vloerplant en wandgemonteerde hangplant met richtbaar zwart wandspotje.
- **Voorstel 2C — Zacht Salie, Boog-prikbord & Houten Jaloezieën:** Warme 50 mm houten jaloezieën met stoffen ladderband, zachte matte saliegroene accentwand, verticaal boogvormig prik-/magneetbord met dunne bronzen rand, messing wandlampje met opaal bolletje en slank open eiken planten- & opbergmeubeltje.

Bekijk alle voorstellen visueel naast de huidige situatie in [docs/index.html](docs/index.html).
