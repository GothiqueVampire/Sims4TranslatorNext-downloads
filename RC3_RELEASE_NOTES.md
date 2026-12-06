# The Sims 4 Translator Next — The Easy Translation Edition

**Version 1.2.7 RC3 Compat — urgent save hotfix**

[English](#english) · [Nederlands](#nederlands)

## English

This maintenance prerelease fixes the problem where unfinished translations prevented saving your work. Existing RC2 installation and settings identities are retained.

### What's fixed?

- **Ctrl+S — Save:** save all entered translations in a regular `.package` file, even when some rows are unfinished, unapproved or contain technical warnings.
- **F12 / Ctrl+Shift+S — Save as…:** choose a new `.package` filename or location. Technical warnings remain visible; review them before using the package in The Sims 4. Earlier JSON projects can still be opened for recovery. No JSON save is required.
- Improved technical error navigation, handling of translatable S/P code content and protection of Sims tokens.
- Enter approves the active row and advances to the next visible pending row; Shift+Enter inserts a newline.
- Fixes for editor focus and scrolling, undo/redo, dictionary replacement, font weights and #/ID column visibility.

### Installation and verification

Close the existing application and back up your translations, projects and RC2 user data. Extract the complete download, verify the SHA-256 checksums, and run Setup. Choose the existing RC2 installation directory for an in-place update. Keep copies of your original mods.

Windows 11 x64: automated tests passed, including upgrade from public RC2 Compat, startup, normal shutdown and settings retention. 335 Python tests and the Windows Qt regression suite passed, including saving all 106 translations with 105 warnings to actual packages. The 53 original native runtime binaries were retained byte-for-byte.

Windows 10 x64 22H2 (build 19045): technically compatible according to analysis; practical verification remains pending. Microsoft Visual C++ Redistributable x64 14.51.36247 or later required. No separate Python installation required.

The installer is unsigned. Verify provenance and checksums; do not disable Windows security protections.

This remains a prerelease. Manual acceptance with a real user project is not yet confirmed.

## Nederlands

Deze onderhoudsprerelease verhelpt het probleem waarbij onvoltooide vertalingen het opslaan blokkeerden. De bestaande RC2-installatie-identiteit en gebruikersinstellingen blijven behouden.

### Wat is opgelost?

- **Ctrl+S — Opslaan:** bewaar alle ingevoerde vertaalteksten in een normaal `.package`-bestand, ook als regels onvoltooid zijn, nog niet goedgekeurd zijn of technische waarschuwingen bevatten.
- **F12 / Ctrl+Shift+S — Opslaan als…:** kies een nieuwe `.package`-bestandsnaam of locatie. Technische waarschuwingen blijven zichtbaar; controleer ze voor gebruik in De Sims 4. Eerdere JSON-projecten blijven te openen voor herstel. Opslaan in JSON is niet verplicht.
- Betere foutnavigatie, behandeling van vertaalbare S/P-code-inhoud en bescherming van Sims-codes.
- Enter keurt de actieve regel goed en gaat naar de volgende zichtbare openstaande regel; Shift+Enter maakt een nieuwe regel.
- Correcties voor editorfocus, scrollpositie, ongedaan maken en opnieuw uitvoeren, woordenboekvervanging, letterdiktes en het tonen/verbergen van # en ID.

### Installatie en verificatie

Sluit de bestaande applicatie en maak een reservekopie van je vertalingen, projecten en RC2-gebruikersgegevens. Pak de volledige download uit, controleer de SHA-256-controlesommen en voer Setup uit. Kies dezelfde installatiemap als RC2 om de bestaande installatie bij te werken. Bewaar kopieën van je oorspronkelijke mods.

Windows 11 x64: automatische tests geslaagd, inclusief upgrade vanaf openbare RC2 Compat, opstarten, normaal afsluiten en behoud van instellingen. 335 Python-tests en de Windows Qt-regressietests zijn geslaagd, inclusief het opslaan van alle 106 vertaalteksten met 105 waarschuwingen in echte packages. De 53 oorspronkelijke native runtimebestanden zijn byte voor byte behouden.

Windows 10 x64 22H2 (build 19045): technisch compatibel volgens analyse; praktijktest staat nog open. Microsoft Visual C++ Redistributable x64 14.51.36247 of nieuwer vereist. Geen aparte Python-installatie nodig.

De installer is niet digitaal ondertekend. Controleer herkomst en controlesommen; schakel Windows-beveiliging niet uit.

Dit blijft een prerelease. De handmatige acceptatietest met een echt gebruikersproject is nog niet bevestigd.

## Maker / Creator

**Bedacht en ontwikkeld door GothiqueSimmer / Created and developed by GothiqueSimmer.**

GothiqueSimmer bepaalt de creatieve visie, functionaliteit, vormgeving en ontwikkelkeuzes. AI-hulpmiddelen ondersteunen programmeren, onderzoek, testen en documentatie.

GothiqueSimmer leads the creative direction, functionality, design and development decisions. AI tools assist with programming, research, testing and documentation.

Independent fan-made software, not affiliated with Electronic Arts or Maxis.
