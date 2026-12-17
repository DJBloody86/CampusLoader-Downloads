# CampusLoader – Unterrichtsmaterial aus dem WBS eCampus herunterladen

CampusLoader lädt das Unterrichtsmaterial deiner Kurse aus dem **WBS eCampus** mit der kompletten Ordnerstruktur auf deinen Rechner – oder direkt in dein OneDrive. Schon geladene Dateien werden übersprungen, nur Neues kommt dazu.

> Kein offizielles Programm der WBS TRAINING SE. Deine Anmeldung bleibt auf deinem Rechner und wird nirgendwohin gesendet außer an den eCampus.

## ⬇️ Download – du brauchst nur **eine** Datei

### 🪟 Windows 10/11
👉 **[CampusLoader.exe herunterladen](https://github.com/DJBloody86/CampusLoader-Downloads/releases/latest/download/CampusLoader.exe)**

Doppelklicken, fertig – kein ZIP nötig.

> **Windows blockiert das Programm?** Das liegt daran, dass CampusLoader (noch) nicht digital signiert ist – das Programm selbst ist harmlos.
>
> - **„Der Computer wurde durch Windows geschützt“:** auf **Weitere Informationen → Trotzdem ausführen** klicken.
> - **„Smart App Control hat diese App blockiert“** (Windows 11, ohne „Trotzdem ausführen“):
>   1. Rechtsklick auf die heruntergeladene **CampusLoader.exe** → **Eigenschaften**
>   2. Auf der Registerkarte **Allgemein** ganz unten bei „Diese Datei stammt von einem anderen Computer …“ das Häkchen **Zulassen** setzen
>   3. **OK** klicken und CampusLoader erneut doppelklicken
>
>   Smart App Control musst du dafür **nicht** ausschalten.

### 🍎 Mac (macOS 11 oder neuer, Apple-Chip und Intel)
👉 **[CampusLoader-Mac.dmg herunterladen](https://github.com/DJBloody86/CampusLoader-Downloads/releases/latest/download/CampusLoader-Mac.dmg)**

Öffnen und **CampusLoader** auf den Ordner **Programme** ziehen. Fertig – kein Terminal nötig.

> Beim ersten Start meldet macOS evtl. „CampusLoader wurde nicht geöffnet“, weil das Programm nicht bei Apple registriert ist. Dann: **Systemeinstellungen → Datenschutz & Sicherheit** → ganz unten bei „CampusLoader“ auf **Dennoch öffnen** klicken und bestätigen. Das ist nur einmal nötig.

### 🐧 Linux (z. B. CachyOS, Ubuntu, Fedora)
👉 **[CampusLoader-Linux.AppImage herunterladen](https://github.com/DJBloody86/CampusLoader-Downloads/releases/latest/download/CampusLoader-Linux.AppImage)**

Doppelklicken. Falls gefragt wird, ob die Datei ausführbar gemacht werden soll: **Ja**. (Sonst: Rechtsklick → Eigenschaften → „Ausführbar“ anhaken.) CampusLoader trägt sich danach selbst ins Startmenü ein.

### Schon installiert?
Dann musst du **nichts** herunterladen. Neue Versionen meldet CampusLoader selbst – einfach im Programm auf **„Jetzt aktualisieren“** klicken.

<details>
<summary>Die anderen Dateien bei den Releases (brauchst du normalerweise nicht)</summary>

| Datei | Wofür |
|---|---|
| CampusLoader-Windows.zip | Ausweichlösung für Windows, falls die .exe nicht startet (z. B. vom Virenscanner blockiert). Installiert sich mit Python. |
| CampusLoader-Mac-Linux.zip | Ausweichlösung für Mac/Linux mit Python und Terminal (`bash install.sh`). |
| sprachen.json | Holt sich das Programm beim Update automatisch. |

</details>

## 🐞 Problem gefunden?

Im Programm unter **Einstellungen → Hilfe → Problem melden**. Es öffnet sich eine fertige E-Mail mit den technischen Angaben (ohne Passwörter, Anmeldedaten und Dateinamen) – du schreibst nur kurz dazu, was passiert ist. Kein Konto nötig.
Wer ein GitHub-Konto hat, kann auch hier melden: **[Problem melden](https://github.com/DJBloody86/CampusLoader-Downloads/issues/new?template=problem.yml)**.

## So geht's

1. Programm starten und im Microsoft-Fenster mit deinem **WBS-Konto** anmelden.
2. **„+ Kurs hinzufügen“**: im eCampus den Ordner deines Kurses öffnen (z. B. „Unterrichtsmaterial“), den Link aus der Adresszeile kopieren und einfügen.
3. **„Herunterladen“** – fertig. Beim nächsten Mal kommt nur noch Neues dazu.

## Was CampusLoader kann

- Unterrichtsmaterial mit Ordnerstruktur laden, mehrere Kurse
- Speichern im eigenen Ordner oder in **OneDrive** (auf Wunsch „nur in der Cloud“)
- **Automatisch nach Neuem suchen** – z. B. stündlich, auch wenn das Fenster zu ist, mit Mitteilung
- **Erinnerungen** an Abgaben und Termine (1 Tag / 3 Std. / 1 Std. vorher)
- **Was ist neu?** – zuletzt geladene Dateien auf einen Blick
- **Termine & Aufgaben** aus dem eCampus-Kalender, auch als Abo fürs Handy
- **Statistik**, helles/dunkles Design und eigene Farbe
- **Sprachen:** Deutsch, English, Türkçe, العربية, Українська, Русский
- **Automatische Updates** – neue Versionen werden im Programm angezeigt und mit einem Klick installiert
