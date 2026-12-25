# AGENTS.md — Werkafspraken voor Keukenverbouwing 2027

Deze instructies gelden voor alle AI-agents die in `C:\devenv\working\keuken2027` werken.

## 1. Projectcontext

- Het **hoofdontwerp van de keuken ligt al vast**: Augustijns Keukens & Interieur (`261401 – Belis Ivan`), vastgelegd in [design_augustijns.jpg](design_augustijns.jpg) en beschreven in [design_augustijns.md](design_augustijns.md).
- Dit project draait om **details, hoeken, wandafwerking, raamdecoratie, verlichting en aankleding** rond dat vaste keukenontwerp.
- Vergelijk voor inspiratie en opbouw met `../berging2027`, maar behandel hier geen herontwerp van de keukenkasten zelf tenzij de gebruiker dat expliciet vraagt.

## 2. Stijlrichtlijn & vaste elementen

- Raadpleeg vóór elk nieuw ontwerpvoorstel [design_augustijns.md](design_augustijns.md).
- Voorstellen mogen **aansluiten bij de Augustijns-stijl** (warm gerookt eik/notelaar, mat kasjmier/zandbeige, licht travertijn, mat zwart, `2700K` strijklicht) **óf bewust een complementair contrast bieden**, afhankelijk van de opdracht.
- Respecteer standaard de **vaste bouwkundige elementen**:
  - bestaande grijze vloertegels en plint,
  - donkerhouten buitendeur- en raamkozijnen,
  - witte deurlijsten.
- Elementen die standaard aanpasbaar zijn: muurkleur, raamdecoratie (verticale lamellen), radiator-aanpak (ombouw of designradiator) en decoratieve/functionele aankleding.

## 3. Mappenstructuur & bestandsconventies

- **Root:** documentatie (`README.md`, `AGENTS.md`, `design_augustijns.md`) en originele hoofdontwerpfoto (`design_augustijns.jpg`).
- **`hoeken/` (of andere onderwerpmappen):** originele, onbewerkte bronfoto's van de gebruiker. **Overschrijf of verwijder originele bronfoto's nooit.**
- **`docs/`:** zelfvoorzienende publicatiemap voor GitHub Pages.
  - `docs/index.html` is de startpagina.
  - `docs/assets/` bevat herbruikbare referentiebeelden (zoals `docs/assets/design_augustijns.jpg`).
  - `docs/<onderwerp>/` (bijv. `docs/hoeken/`) bevat geoptimaliseerde *voor*-foto's, gegenereerde impressies en bijbehorende markdown-fiches.
  - Gebruik in HTML en Markdown binnen `docs/` **uitsluitend relatieve paden** zodat GitHub Pages correct werkt.

## 4. EXIF-oriëntatieregel (kritiek bij smartphonefoto's!)

Smartphonefoto's kunnen een `EXIF-Orientation`-tag bevatten die verschillend wordt geïnterpreteerd door browsers, PowerShell en beeldgeneratoren:

1. Controleer bij **elke nieuwe bronfoto** de afmetingen en EXIF-oriëntatietag (`PropertyId 274`).
2. Let op dat sommige foto's (zoals `design_augustijns.jpg`) al rechtop in de pixels staan ondanks een EXIF-tag — **controleer altijd visueel** voordat je roteert!
3. Maak vóór gebruik in `image-generator` of HTML een **rechtopstaande, EXIF-gestripte, web-geoptimaliseerde kopie** in `docs/` (max. `1600 px` op de langste zijde, JPEG kwaliteit ~88).
4. Verifieer elke gemaakte kopie visueel met `read_file`.

## 5. Werkwijze voor ontwerpvoorstellen

1. **Analyseer** de bronfoto's en benoem wat vast blijft en wat aangepast wordt.
2. **Werk voorstellen gestructureerd uit** (in Nederlands): concept/titel, stijlrichting, kleurenpalet met hex-codes, concrete ingrepen, praktische voor- en nadelen, en globale kostenindicatie (België/Nederland).
3. **Genereer fotorealistische impressies** met de `image-generator` subagent:
   - Geef altijd het exacte pad naar de rechtopstaande *voor*-foto in `docs/` mee om perspectief, vloer, kozijnen en deurlijsten natuurgetrouw te behouden.
   - Geef `docs/assets/design_augustijns.jpg` extra mee als stijlreferentie wanneer een voorstel in de Augustijns-stijl wordt ontworpen.
   - Sla gegenereerde beelden op in `docs/<onderwerp>/`.
4. **Inspecteer elk gegenereerd beeld visueel** met `read_file`: controleer oriëntatie, behoud van vaste elementen, geloofwaardigheid van lichtinval en afwezigheid van grote artefacten.
5. **Werk `docs/index.html` bij** zodat nieuwe voorstellen netjes naast de huidige situatie te vergelijken zijn (incl. lightbox en juiste `aspect-ratio` voor staand/liggend beeld).

## 6. Git & GitHub Pages

- Standaardbranch is **`main`**.
- Repository: `https://github.com/IvanBelis/keuken2027`
- Doel-URL GitHub Pages: `https://ivanbelis.github.io/keuken2027/` (branch `main`, map `/docs`).
- **BELANGRIJK:** Voer **nooit automatisch** `git push` uit en activeer GitHub Pages **nooit** zonder expliciete opdracht van de gebruiker. Bereid alles lokaal klaar in `docs/` en wacht op bevestiging.
