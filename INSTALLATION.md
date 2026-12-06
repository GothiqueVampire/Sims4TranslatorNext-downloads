# Installation guide · Installatiehandleiding

**The Sims 4 Translator Next — The Easy Translation Edition**  
Version / Versie: **1.2.7 RC3 Compat**

[English](#english) · [Nederlands](#nederlands) · [Project README](README.md)

## English

### 1. Before you install

RC3 Compat is a prerelease, not a final stable version.

| Requirement | Details |
|---|---|
| Windows 11 x64 | Automated installation and upgrade tests passed |
| Windows 10 x64 22H2 | Build `19045`; technically compatible based on analysis, practical testing pending |
| Older Windows versions / 32-bit Windows | Not supported by this installer |
| Microsoft Visual C++ Redistributable | x64, version 14.51.36247 or later |

You do not need to install Python or pip. A command prompt is not needed to install or use the application. PowerShell is used below only to verify download integrity.

RC3 updates the existing RC2 installation and retains the RC2 settings profile, separate from the official beta. Close RC2 and back up your translations and settings before updating. The Start menu shortcut retains the RC2 name.

### 2. Download and check the files

1. Download the [RC3 Compat ZIP](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/download/v1.2.7-rc.3-compat/Sims4TranslatorNext-Windows10-11-x64-1.2.7-RC3-Compat.zip) and the [separate SHA-256 checksum](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/download/v1.2.7-rc.3-compat/SHA256.txt) from the official GitHub release.
2. Verify the ZIP using the instructions under [Checking the SHA-256 checksums](#checking-the-sha-256-checksums).
3. Right-click the ZIP in File Explorer, select **Extract All**, and open the extracted folder.
4. Verify the extracted Setup file against the checksum file inside the ZIP before running it.

**Do not run Setup if a checksum differs or the source of the download is uncertain.** A matching checksum confirms that the file matches the published checksum; it is not a digital signature or a guarantee that software is safe.

### 3. Install and start the application

1. Double-click `Sims4TranslatorNext-Windows-1.2.7-RC3-Setup.exe` in the extracted folder.
2. Follow the installer instructions. If the required Visual C++ runtime is missing, Setup offers to open the [official Microsoft download page](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/). Install the required x64 runtime and start Setup again.
3. When installation is complete, open **The Sims 4 Translator Next - RC2** from the Start menu or the optional desktop shortcut.
4. You can now begin translating. See the [project README](README.md#english) and the built-in user guide for the translation workflow.

### 4. Windows security messages

The installer is **not digitally signed**. Windows may show a SmartScreen warning or identify the publisher as unknown.

Only consider continuing after confirming that the installer came from this official download project and that both checksums match. Read any security warnings carefully. If you are unsure, stop and [report the problem](REPORTING.md#english). Do not disable your antivirus or Windows security protections.

### 5. Updating or uninstalling

- Before installing a newer version, save your work and back up your translation projects, exported packages and any personal settings you need to keep.
- Read the release notes for the new version before installing it. RC3 shares the RC2 installation and settings profile; the official beta remains separate. Choose the existing RC2 installation folder when updating.
- To uninstall RC3, open Windows **Settings > Apps**, find The Sims 4 Translator Next - RC2 in the installed apps list and select **Uninstall**. Check the entry carefully if you also have the official beta installed.
- Do not assume uninstalling or updating will preserve every setting or project file. Keep your backups.

### 6. Common installation problems

| Problem | What to do |
|---|---|
| Setup refuses to install on Windows | Press Windows + R, enter `winver` and check your Windows version and build against the requirements above. |
| Visual C++ runtime is missing | Use the official Microsoft link above and install the required x64 runtime, then run Setup again. |
| Windows reports an unknown publisher | Follow the download verification and security instructions above. |
| ZIP will not extract or checksum differs | Download the files again from the official release. Do not run a mismatched installer. |
| The app does not open or closes unexpectedly | Record the exact error message, Windows build and application version, then report the problem. |

[Report a problem](REPORTING.md#english)

### Checking the SHA-256 checksums

To check the ZIP, put the ZIP and its separately downloaded checksum file in the same folder. Open that folder in File Explorer, type `powershell` in the address bar and press Enter. Run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Sims4TranslatorNext-Windows10-11-x64-1.2.7-RC3-Compat.zip'
```

Compare the displayed Hash with the separately downloaded `SHA256.txt`. After extracting the ZIP, open PowerShell in the extracted folder the same way and run:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Sims4TranslatorNext-Windows-1.2.7-RC3-Setup.exe'
```

Compare the result with the checksum for Setup in the `SHA256.txt` **inside** the ZIP. Both values must match their respective published checksums.

### What is included in the download?

The ZIP contains Setup, a bilingual `LEES-MIJ.md` installation guide, checksums, license notices in the `Licenties` folder, and `Bibliotheek-broncode-Windows.zip` with library source archives for Qt, PySide6, Shiboken6 and Mesa. You only need to run Setup to install the application. This online guide is available in English and Dutch.

### What has been tested?

RC3 passed 335 Python tests, Windows Qt regression tests, clean installation, launch, normal exit, and an in-place upgrade from the original RC2 Compat installer with retained settings. Manual Save and Save As retained all 106 entered translations in genuine packages despite 105 technical warnings, without altering original mods. A user practical test confirmed that saving worked without the previous error dialog. Technical warnings still need review before using the package in The Sims 4.

Windows 10 x64 22H2 has been assessed for technical compatibility. Installation and use have not yet been verified in practice.

[Back to the prerelease](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/tag/v1.2.7-rc.3-compat) · [Project README](README.md#english)

**GothiqueSimmer is the creator and developer.** AI tools assisted with research, programming, testing and documentation. The Sims 4 Translator Next is an independent tool. EA and Maxis are unaffiliated with this release.

---

## Nederlands

### 1. Voordat je installeert

RC3 Compat is een prerelease en nog geen definitieve stabiele versie.

| Vereiste | Details |
|---|---|
| Windows 11 x64 | Automatische installatie- en upgradetests geslaagd |
| Windows 10 x64 22H2 | Build `19045`; technisch compatibel volgens analyse, praktijktest staat nog open |
| Oudere Windows-versies / 32-bits Windows | Niet ondersteund door deze installer |
| Microsoft Visual C++ Redistributable | x64, versie 14.51.36247 of nieuwer |

Je hoeft geen Python of pip te installeren. Voor het installeren en gebruiken van het programma is geen opdrachtprompt nodig. PowerShell wordt hieronder uitsluitend gebruikt om de download te controleren.

RC3 werkt de bestaande RC2-installatie bij en behoudt het RC2-instellingenprofiel, los van de officiële bèta. Sluit RC2 en maak een back-up van je vertalingen en instellingen voordat je bijwerkt. De snelkoppeling behoudt de RC2-naam.

### 2. Downloaden en bestanden controleren

1. Download de [RC3 Compat-ZIP](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/download/v1.2.7-rc.3-compat/Sims4TranslatorNext-Windows10-11-x64-1.2.7-RC3-Compat.zip) en het [losse SHA-256-controlebestand](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/download/v1.2.7-rc.3-compat/SHA256.txt) via de officiële GitHub-release.
2. Controleer de ZIP met de instructies onder [SHA-256-controlesommen controleren](#sha-256-controlesommen-controleren).
3. Klik in Windows Verkenner met de rechtermuisknop op de ZIP, kies **Alles uitpakken** en open de uitgepakte map.
4. Controleer het uitgepakte Setup-bestand aan de hand van het controlebestand in de ZIP voordat je het uitvoert.

**Start Setup niet als een controlesom afwijkt of de herkomst van de download onzeker is.** Een overeenkomende controlesom bevestigt dat het bestand overeenkomt met de gepubliceerde controlesom; het is geen digitale handtekening of garantie dat software veilig is.

### 3. Het programma installeren en starten

1. Dubbelklik op `Sims4TranslatorNext-Windows-1.2.7-RC3-Setup.exe` in de uitgepakte map.
2. Volg de installatie-instructies. Als de vereiste Visual C++-runtime ontbreekt, biedt Setup aan om de [officiële Microsoft-downloadpagina](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/) te openen. Installeer de vereiste x64-runtime en start Setup daarna opnieuw.
3. Open na de installatie **The Sims 4 Translator Next - RC2** via het startmenu of de optionele bureaubladsnelkoppeling.
4. Je kunt nu beginnen met vertalen. Bekijk de [README](README.md#nederlands) en de ingebouwde handleiding voor de vertaalworkflow.

### 4. Windows-beveiligingsmeldingen

De installer is **niet digitaal ondertekend**. Windows kan een SmartScreen-waarschuwing of een melding over een onbekende uitgever tonen.

Overweeg alleen verder te gaan nadat je hebt vastgesteld dat de installer afkomstig is van dit officiële downloadproject en beide controlesommen overeenkomen. Lees beveiligingsmeldingen zorgvuldig. Twijfel je, stop dan en [meld het probleem](REPORTING.md#nederlands). Schakel je antivirusprogramma of Windows-beveiliging niet uit.

### 5. Bijwerken of verwijderen

- Sla vóór het installeren van een nieuwere versie je werk op en maak een back-up van je vertaalprojecten, geëxporteerde packages en persoonlijke instellingen die je wilt bewaren.
- Lees de release-opmerkingen van de nieuwe versie voordat je installeert. RC3 gebruikt dezelfde installatie en hetzelfde instellingenprofiel als RC2; de officiële bèta blijft apart. Kies bij het bijwerken de bestaande RC2-installatiemap.
- Om RC3 te verwijderen, open je in Windows **Instellingen > Apps**, zoek je The Sims 4 Translator Next - RC2 in de lijst met geïnstalleerde apps en kies je **Verwijderen**. Controleer de vermelding goed als je ook de officiële bèta hebt geïnstalleerd.
- Ga er niet automatisch van uit dat alle instellingen en projectbestanden behouden blijven bij het verwijderen of bijwerken. Bewaar je back-ups.

### 6. Veelvoorkomende installatieproblemen

| Probleem | Wat kun je doen? |
|---|---|
| Setup weigert te installeren op Windows | Druk op Windows + R, typ `winver` en vergelijk je Windows-versie en build met de vereisten hierboven. |
| Visual C++-runtime ontbreekt | Gebruik de officiële Microsoft-link hierboven, installeer de vereiste x64-runtime en start Setup opnieuw. |
| Windows meldt een onbekende uitgever | Volg de instructies voor downloadcontrole en beveiliging hierboven. |
| ZIP kan niet worden uitgepakt of controlesom wijkt af | Download de bestanden opnieuw via de officiële release. Voer een installer met een afwijkende controlesom niet uit. |
| Het programma opent niet of sluit onverwacht af | Noteer de exacte foutmelding, Windows-build en programmaversie en meld het probleem. |

[Een probleem melden](REPORTING.md#nederlands)

### SHA-256-controlesommen controleren

Plaats voor de ZIP-controle de ZIP en het los gedownloade controlebestand in dezelfde map. Open die map in Windows Verkenner, typ `powershell` in de adresbalk en druk op Enter. Voer uit:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Sims4TranslatorNext-Windows10-11-x64-1.2.7-RC3-Compat.zip'
```

Vergelijk de getoonde Hash met het los gedownloade bestand `SHA256.txt`. Open na het uitpakken van de ZIP op dezelfde manier PowerShell in de uitgepakte map en voer uit:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Sims4TranslatorNext-Windows-1.2.7-RC3-Setup.exe'
```

Vergelijk de uitkomst met de controlesom van Setup in het bestand `SHA256.txt` **in** de ZIP. Beide waarden moeten overeenkomen met hun eigen gepubliceerde controlesom.

### Wat zit er in de download?

De ZIP bevat Setup, een tweetalige installatiehandleiding `LEES-MIJ.md`, controlesommen, licentieteksten in de map `Licenties` en `Bibliotheek-broncode-Windows.zip` met bronarchieven voor Qt, PySide6, Shiboken6 en Mesa. Voor de installatie van het programma hoef je alleen Setup uit te voeren. Deze online handleiding is in het Engels en Nederlands beschikbaar.

### Wat is er getest?

RC3 doorstond 335 Python-tests, Windows Qt-regressietests, een schone installatie, opstarten, normaal afsluiten en een upgrade vanaf de oorspronkelijke RC2 Compat-installer met behoud van instellingen. Opslaan en Opslaan als bewaarden alle 106 ingevoerde vertaalteksten in echte packages ondanks 105 technische waarschuwingen, zonder de originele mods te wijzigen. Een praktijktest door de gebruiker bevestigde dat opslaan lukte zonder de eerdere foutmelding. Technische waarschuwingen moeten nog worden gecontroleerd voordat je het package in De Sims 4 gebruikt.

Windows 10 x64 22H2 is technisch beoordeeld op compatibiliteit. Installatie en werking zijn nog niet in de praktijk bevestigd.

[Terug naar de prerelease](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/tag/v1.2.7-rc.3-compat) · [Project-README](README.md#nederlands)

**GothiqueSimmer is de maker en ontwikkelaar.** AI-hulpmiddelen ondersteunden onderzoek, programmeren, testen en documentatie. The Sims 4 Translator Next is een onafhankelijk hulpmiddel. EA en Maxis zijn niet betrokken bij deze uitgave.
