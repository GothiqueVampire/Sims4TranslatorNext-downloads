# The Sims 4 Translator Next
### The Easy Translation Edition

[English](#english) | [Nederlands](#nederlands)

---

## English

**The Sims 4 Translator Next — The Easy Translation Edition** is a Windows desktop application designed to make translating *The Sims 4* mods easier, safer and more accessible.

The application is intended for both beginning and experienced translators, with particular attention to preserving existing translations when mods are updated.

The application name deliberately does not include a personal translator name. You can enter your own translator name in the settings, where it is used for your translation files and project information.

### Current versions

- **Official Beta:** 1.2
- **Latest prerelease:** 1.2.7 RC3 Compat

The latest prerelease is distributed as a standard Windows installer. There is no need to install Python or pip, or use the command prompt.

### Download

- [Latest prerelease – 1.2.7 RC3 Compat](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/tag/v1.2.7-rc.3-compat)
- [All releases](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases)
- [Installation guide](INSTALLATION.md#english)
- [Report an issue](REPORTING.md#english)

### Key features

**Mod management and translation**

- Import one or multiple original Sims 4 `.package` mods.
- Import one or multiple existing translation packages.
- Detect mod updates by comparing stable STBL identities and stored English source text.
- Preserve unchanged, reviewed translations and clearly identify new or modified source text.
- Support for multiple Sims 4 target languages.
- Optional DeepL API integration with usage and quota information.
- Manual translation, review, dictionary, update detection and saving remain available without a DeepL API key.
- Protection of Sims placeholders, tokens, formatting and line structure.
- Genuine translation-only `.package` export.

**Translation memory and dictionary**

- Translation memory and a personal, language-specific dictionary.
- Translation alternatives and synonyms for selected words and terms.
- Context-aware term recognition to reduce incorrect word-for-word replacements.
- Apply preferred translations to safe, exact matches while skipping uncertain combinations.

**Workflow and organisation**

- Clear, read-only English source text alongside the editable translation.
- Status indicators for new, modified, review-required and completed translations.
- Search, filters and progress tracking.
- Autosave and recovery options.
- Undo and redo for supported editing operations.

**Interface and accessibility**

- Application interface available in English, Dutch, German and French.
- Adjustable readability, font size, contrast and a distraction-reduced review mode.
- Light, dark and custom appearance options, including personal backgrounds.
- Personal application settings are preserved between sessions.
- Built-in user guide available in English, Dutch, German and French.

### Translation workflow

1. Import the original mod.
2. Import an existing translation, if available.
3. Review new or modified source text.
4. Use automatic translation, the dictionary or manual editing where needed.
5. Mark reviewed translations as completed.
6. Save your translation directly as a `.package` using Save or Save As. Unfinished translations and technical warnings do not prevent manual saving; review the warnings before using the package in The Sims 4.

The application is designed to avoid unnecessarily overwriting previously reviewed translations when a mod is updated.

### Dictionary and terminology

The built-in dictionary is intended to support natural translations rather than relying solely on literal, word-for-word replacements.

For example, selecting the English word **Food** can display multiple translation alternatives and synonyms. A preferred translation can be remembered and reused for safe, exact matches.

Word combinations are handled more carefully. Terms such as **Food Stall** or **Baby Food** should be considered as complete terms before individual word preferences are applied. This helps prevent overly literal or contextually incorrect translations.

### Windows compatibility

| Operating system | Status |
|---|---|
| Windows 11 x64 | Tested |
| Windows 10 x64 22H2 – Build 19045 | Technically compatible based on analysis; practical testing pending |
| Older Windows versions | Not supported by the RC3 Compat installer |
| macOS and Linux | No native release currently available |

**Additional requirement:** Microsoft Visual C++ Redistributable x64 14.51.36247 or later.

### Installation

1. Download the latest RC3 Compat ZIP from the Releases page.
2. Verify the download using the supplied SHA-256 checksum.
3. Extract the ZIP file.
4. Run `Sims4TranslatorNext-Windows-1.2.7-RC3-Setup.exe`.
5. Follow the installation instructions.

No separate Python installation is required.

The installer is currently unsigned. Windows may display a SmartScreen warning or identify the publisher as unknown. Instructions for verifying the download are provided in the installation guide.

RC3 Compat updates the existing RC2 installation and retains its settings profile, separate from the official beta. The installed shortcut still uses the RC2 name.

### Project status

The Sims 4 Translator Next is still in development and is being tested with Sims 4 translation workflows.

Feedback, suggestions and bug reports are welcome, particularly regarding unusual package structures, language-specific terminology, mod updates and Windows 10 compatibility.

When reporting an issue, please include your application version, Windows version, steps to reproduce the problem and any relevant error messages.

Do not share personal files, passwords or API keys in public issue reports.

[Report a problem on GitHub](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/issues)

### Creator and development

**Created and developed by GothiqueSimmer.**

The concept, creative direction, functionality, design and development decisions are led by GothiqueSimmer.

AI tools assist with research, programming, testing and documentation as part of the development process.

The Sims 4 Translator Next is an independent fan-made tool and is not affiliated with Electronic Arts or Maxis.

---

## Nederlands

**The Sims 4 Translator Next — The Easy Translation Edition** is een Windows-desktopprogramma dat is ontworpen om het vertalen van *The Sims 4*-mods makkelijker, veiliger en toegankelijker te maken.

Het programma is bedoeld voor zowel beginnende als ervaren vertalers, met bijzondere aandacht voor het behouden van bestaande vertalingen wanneer mods worden bijgewerkt.

De programmanaam bevat bewust geen persoonlijke vertalersnaam. Je eigen vertalersnaam kun je in de instellingen invullen en wordt gebruikt voor je eigen vertaalbestanden en projectgegevens.

### Huidige versies

- **Officiële bèta:** 1.2
- **Nieuwste prerelease:** 1.2.7 RC3 Compat

De nieuwste prerelease wordt geleverd als een normale Windows-installer. Gebruikers hoeven geen Python of pip te installeren en hoeven geen opdrachtprompt te gebruiken.

### Downloaden

- [Nieuwste prerelease – 1.2.7 RC3 Compat](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/tag/v1.2.7-rc.3-compat)
- [Alle releases](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases)
- [Installatiehandleiding](INSTALLATION.md#nederlands)
- [Een probleem melden](REPORTING.md#nederlands)

### Belangrijkste functies

**Modbeheer en vertalen**

- Eén of meerdere originele Sims 4 `.package`-mods importeren.
- Eén of meerdere bestaande vertaalpackages importeren.
- Mod-updates herkennen door stabiele STBL-identiteiten en opgeslagen Engelse brontekst te vergelijken.
- Ongewijzigde, gecontroleerde vertalingen behouden en nieuwe of gewijzigde brontekst duidelijk markeren.
- Ondersteuning voor meerdere Sims 4-doeltalen.
- Optionele DeepL API-koppeling met gebruiks- en quotainformatie.
- Handmatig vertalen, controleren, woordenboek, updatecontrole en opslaan blijven beschikbaar zonder DeepL API-key.
- Bescherming van Sims-placeholders, tokens, opmaak en regelstructuur.
- Echte translation-only `.package`-export.

**Vertaalgeheugen en woordenboek**

- Vertaalgeheugen en een persoonlijk, taalgebonden woordenboek.
- Vertaalopties en synoniemen voor geselecteerde woorden en termen.
- Slimmere termherkenning om onjuiste woord-voor-woordvervangingen te verminderen.
- Voorkeursvertalingen toepassen op veilige, exacte overeenkomsten en twijfelachtige combinaties overslaan.

**Workflow en organisatie**

- Duidelijke, alleen-lezen Engelse brontekst naast de bewerkbare vertaling.
- Statussen voor nieuwe, gewijzigde, te controleren en voltooide teksten.
- Zoeken, filters en voortgang bijhouden.
- Autosave en herstelmogelijkheden.
- Ongedaan maken en opnieuw uitvoeren voor ondersteunde bewerkingen.

**Interface en toegankelijkheid**

- Programma-interface in Nederlands, Engels, Duits en Frans.
- Instelbare leesbaarheid, lettergrootte, contrast en rustige controleweergave.
- Licht, donker en aangepast uiterlijk, inclusief eigen achtergronden.
- Persoonlijke programma-instellingen worden tussen sessies onthouden.
- Ingebouwde handleiding in Nederlands, Engels, Duits en Frans.

### Vertaalworkflow

1. Importeer de originele mod.
2. Importeer een bestaande vertaling als je die hebt.
3. Controleer nieuwe of gewijzigde brontekst.
4. Gebruik automatisch vertalen, het woordenboek of handmatig bewerken waar nodig.
5. Markeer gecontroleerde vertalingen als voltooid.
6. Sla je vertaling rechtstreeks op als `.package` met Opslaan of Opslaan als. Onvoltooide vertalingen en technische waarschuwingen blokkeren handmatig opslaan niet; controleer de waarschuwingen voor gebruik in De Sims 4.

Het programma is ontworpen om bij mod-updates niet onnodig eerder gecontroleerde vertalingen te overschrijven.

### Woordenboek en termen

Het ingebouwde woordenboek is bedoeld om natuurlijker te vertalen in plaats van uitsluitend letterlijk woord voor woord.

Als je bijvoorbeeld het Engelse woord **Food** selecteert, kan het programma meerdere vertaalopties en synoniemen tonen. Een voorkeursvertaling kan worden onthouden en opnieuw worden gebruikt bij veilige, exacte overeenkomsten.

Woordcombinaties worden voorzichtiger behandeld. Termen zoals **Food Stall** of **Baby Food** moeten eerst als complete term worden bekeken voordat losse woordvoorkeuren worden toegepast. Zo worden te letterlijke of contextueel onjuiste vertalingen beter voorkomen.

### Windows-compatibiliteit

| Besturingssysteem | Status |
|---|---|
| Windows 11 x64 | Getest |
| Windows 10 x64 22H2 – Build 19045 | Technisch compatibel volgens analyse; praktijktest staat nog open |
| Oudere Windows-versies | Niet ondersteund door de RC3 Compat-installer |
| macOS en Linux | Momenteel geen native release beschikbaar |

**Aanvullende vereiste:** Microsoft Visual C++ Redistributable x64 14.51.36247 of nieuwer.

### Installatie

1. Download de nieuwste RC3 Compat-ZIP via de Releases-pagina.
2. Controleer de download met de meegeleverde SHA-256-controlesom.
3. Pak het ZIP-bestand uit.
4. Start `Sims4TranslatorNext-Windows-1.2.7-RC3-Setup.exe`.
5. Volg de installatie-instructies.

Er is geen aparte Python-installatie nodig.

De installer is momenteel niet digitaal ondertekend. Windows kan daarom een SmartScreen-waarschuwing of een melding over een onbekende uitgever tonen. In de installatiehandleiding staat hoe je de download kunt controleren.

RC3 Compat werkt de bestaande RC2-installatie bij en behoudt het bijbehorende instellingenprofiel, los van de officiële bèta. De snelkoppeling behoudt de RC2-naam.

### Projectstatus

The Sims 4 Translator Next is nog in ontwikkeling en wordt getest met Sims 4-vertaalworkflows.

Feedback, suggesties en foutmeldingen zijn welkom, vooral bij ongebruikelijke package-structuren, taalspecifieke formuleringen, mod-updates en Windows 10-compatibiliteit.

Vermeld bij een probleemmelding je programmaversie, Windows-versie, de stappen waarmee het probleem ontstaat en eventuele foutmeldingen.

Deel geen persoonlijke bestanden, wachtwoorden of API-sleutels in openbare probleemmeldingen.

[Een probleem melden via GitHub](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/issues)

### Maker en ontwikkeling

**Bedacht en ontwikkeld door GothiqueSimmer.**

Het concept, de creatieve visie, functionaliteit, vormgeving en ontwikkelkeuzes worden bepaald door GothiqueSimmer.

AI-hulpmiddelen ondersteunen het onderzoek, programmeren, testen en documenteren tijdens het ontwikkelproces.

The Sims 4 Translator Next is een onafhankelijk, door een fan ontwikkeld hulpmiddel en is niet verbonden aan Electronic Arts of Maxis.
