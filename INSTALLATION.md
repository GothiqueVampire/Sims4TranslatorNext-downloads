# The Sims 4 Translator Next 1.2.7 RC2 Compat

[English](#english) · [Nederlands](#nederlands)

## English

### Compatibility and requirements

- **Windows 11 x64** was tested on build `26100`. The Compat installer completed successfully, and the installed app started, closed normally and was uninstalled. The same RC2 app files were also tested on Windows 11 with synthetic mods. Import, editing, export and reopening passed. A missing Sims code produced an immediate warning and blocked the invalid export. The original mods remained byte-for-byte identical.
- **Windows 10 x64 22H2** meets the technical requirements based on analysis. Build `19045` meets the installer minimum. Installation and use on Windows 10 have yet to be tested.
- Setup requires **Microsoft Visual C++ Redistributable x64 14.51.36247 or later**.

### Install

1. Download the [RC2 Compat ZIP](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/download/v1.2.7-rc.2-compat/Sims4TranslatorNext-Windows10-11-x64-1.2.7-RC2-Compat.zip). Compare its SHA-256 with the [checksum next to the download](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/download/v1.2.7-rc.2-compat/SHA256.txt), then extract the ZIP.
2. **The installer is unsigned.** Windows may display a security warning or identify the publisher as unknown. Compare the SHA-256 of the extracted setup with `SHA256.txt` **inside** the ZIP before running it. Run this command in PowerShell from the extracted folder.

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\Sims4TranslatorNext-Windows10-11-x64-1.2.7-RC2-Compat-Setup.exe'
   ```

3. Run Setup. If the required runtime is missing, Setup offers to open the [official Microsoft download page](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/). Install the x64 runtime and run Setup again.
4. Open **The Sims 4 Translator Next - RC2** from the Start menu or the optional desktop shortcut. RC2 has its own installation folder and settings, separate from the official beta. An earlier RC2 installation shares the same RC2 profile.

The ZIP includes a Dutch `LEES-MIJ.md`. This online guide is available in both languages. The `Licenties` folder contains license notices and source references. `Bibliotheek-broncode-Windows.zip` contains source archives for Qt, PySide6, Shiboken6 and Mesa. You only need Setup to install the app.

[How to report a problem](REPORTING.md#english) · [Back to the prerelease](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/tag/v1.2.7-rc.2-compat)

**GothiqueSimmer is the creator and developer.** AI tools assisted with research, programming, testing and documentation. The Sims 4 Translator Next is an independent tool. EA and Maxis are unaffiliated with this release.

## Nederlands

### Compatibiliteit en vereisten

- **Windows 11 x64** is getest op build `26100`. De installatie met de Compat-installer slaagde. De geïnstalleerde app startte, sloot normaal af en is daarna verwijderd. Dezelfde RC2-appbestanden zijn op Windows 11 ook getest met synthetische mods. Importeren, bewerken, exporteren en teruglezen zijn geslaagd. Een ontbrekende Sims-code gaf direct een waarschuwing en blokkeerde de ongeldige export. De oorspronkelijke mods bleven byte voor byte gelijk.
- **Windows 10 x64 22H2** voldoet volgens analyse aan de technische vereisten. Build `19045` voldoet aan de installatiegrens. Installatie en werking op Windows 10 moeten nog in de praktijk worden getest.
- Setup vereist **Microsoft Visual C++ Redistributable x64 14.51.36247 of nieuwer**.

### Installeren

1. Download de [RC2 Compat-ZIP](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/download/v1.2.7-rc.2-compat/Sims4TranslatorNext-Windows10-11-x64-1.2.7-RC2-Compat.zip). Vergelijk de SHA-256 met de [controlesom naast de download](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/download/v1.2.7-rc.2-compat/SHA256.txt) en pak de ZIP uit.
2. **De installer is ongetekend.** Windows kan een beveiligingsmelding of een melding over een onbekende uitgever tonen. Vergelijk de SHA-256 van het uitgepakte Setup-bestand met `SHA256.txt` **in** de ZIP voordat je Setup uitvoert. Gebruik deze opdracht in PowerShell vanuit de uitgepakte map.

   ```powershell
   Get-FileHash -Algorithm SHA256 -LiteralPath '.\Sims4TranslatorNext-Windows10-11-x64-1.2.7-RC2-Compat-Setup.exe'
   ```

3. Voer Setup uit. Als de vereiste runtime ontbreekt, biedt Setup aan om de [officiële Microsoft-downloadpagina](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/) te openen. Installeer de x64-runtime en voer Setup daarna opnieuw uit.
4. Open **The Sims 4 Translator Next - RC2** via het startmenu of de optionele bureaubladsnelkoppeling. RC2 heeft een eigen installatiemap en instellingen, apart van de officiële bèta. Een eerdere RC2-installatie gebruikt hetzelfde RC2-profiel.

In de ZIP staat een Nederlandstalige `LEES-MIJ.md`. Deze online handleiding is in beide talen beschikbaar. In de map `Licenties` staan licentieteksten en bronvermeldingen. `Bibliotheek-broncode-Windows.zip` bevat bronarchieven voor Qt, PySide6, Shiboken6 en Mesa. Voor de installatie van de app heb je alleen Setup nodig.

[Een probleem melden](REPORTING.md#nederlands) · [Terug naar de prerelease](https://github.com/GothiqueVampire/Sims4TranslatorNext-downloads/releases/tag/v1.2.7-rc.2-compat)

**GothiqueSimmer is de maker en ontwikkelaar.** AI-hulpmiddelen ondersteunden onderzoek, programmeren, testen en documentatie. The Sims 4 Translator Next is een onafhankelijk hulpmiddel. EA en Maxis zijn niet betrokken bij deze uitgave.
