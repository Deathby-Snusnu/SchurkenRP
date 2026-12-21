# Readme

## Aktueller Quellstand: 0.2.6 (unveröffentlicht)

Optionale persönliche Textpriorität pro Charakter/App: `/srp personal chance [0-100]` (ohne Zahl: Status). 100 = persönliche Pools bevorzugen und bisherige Standard-Fallbacks (voreingestellt), 0 = nur Standard, 1–99 = gewichtete Quellenwahl mit Rückfall auf die jeweils andere verfügbare Quelle. Gilt jeweils für normale RP-Texte, Ambient und innerhalb des bestehenden MusicRP-Zufallschecks. Vorhandene lokalisierte und ältere persönliche Pools bleiben unverändert; keine Migration, keine Charakternamen, kein neuer Chat-Ausgabeweg. Die Priorität ist keine zusätzliche Chat-Auslösewahrscheinlichkeit.

## Historischer Quellstand: 0.2.5 (unveröffentlicht)

Persönliche Ambient- und MusicRP-Texte verwenden weiterhin die bestehenden, charaktergebundenen `personalTextsByLocale`-Pools. Ambient: `AMBIENT_DEFAULT`. MusicRP: `MUSIC_<ZAUBERSCHLÜSSEL>` nach bestandenem bestehendem MusicRP-Aktivierungs- und Zufallscheck. Reguläre persönliche Zaubertexte behalten Vorrang; fehlende oder ungültige persönliche Sonderpools fallen auf die bisherigen Sammlungen zurück. Kein neuer automatischer Chatversand, keine Migration und keine fest verdrahteten Charakternamen.

Für Ambient und MusicRP im RPTextStudio (ab 2.3.0 über „Persönliche Texte“ als neue lokalisierte persönliche Schlüssel anlegbar):

- `AMBIENT_DEFAULT`: eigene Ambient-Pooltexte in der gewählten RP-Ausgabesprache.
- `MUSIC_SINISTER_STRIKE` (Beispiel): eigener MusicRP-Pool für einen bestehenden Zauberschlüssel, nur bei aktiviertem MusicRP und erfolgreicher Zufallsprüfung. Normale persönliche Zaubertexte bleiben vorrangig.
- Ambient-Texte ohne Zielplatzhalter; MusicRP-Texte ebenfalls ohne Ziel-/Begleiterplatzhalter. `%%` ergibt ein Prozentzeichen. Sternchen-Emotes nutzen den bestehenden Ausgabeweg.
- Die Sonderpools sind in der bestehenden persönlichen Schlüsselsammlung gespeichert und können über deren gewöhnliche manuelle Textfunktion weiterhin ausdrücklich aufgerufen werden. Keine automatische neue Chat-Ausgabe. Leere/ungültige Pools oder nicht ausgewählte Sprachen ändern nichts an der Standardauswahl.

## Historischer Quellstand: 0.2.4 (unveröffentlicht)

Charaktergebundene RP-Texte: optionales, sprachbezogenes `personalTextsByLocale` in der bestehenden `SchurkenRP_CharacterDB` (deDE/enUS/frFR). Gültiger persönlicher Pool der aktuellen RP-Ausgabesprache hat Vorrang, danach vorhandener sprachunabhängiger `personalTexts`-Pool und die reguläre Textauswahl. Keine Migration oder Löschung der alten Daten; fehlende/ungültige neue Pools fallen zurück. Keine automatische Chat-Ausgabe. Editor-Verwaltung und Live-Abnahme folgen separat.

### Sprachbezogene persönliche Textpools

Bei geschlossenem WoW die charakterbezogene SavedVariables-Datei zunächst sichern. Optionaler zusätzlicher Eintrag innerhalb der vorhandenen DB (Beispiel, keine vollständige Datei):

```lua
personalTextsByLocale = {
    deDE = { SINISTER_STRIKE = { "Mein eigener RP-Text." } },
    enUS = { SINISTER_STRIKE = { "My own RP line." } },
    frFR = { SINISTER_STRIKE = { "Mon texte RP." } },
},
```

Flache Listen oder `ziel`/`gruppe`-Pools; `%s` nur bei erlaubtem Ziel, `%%` für Prozentzeichen. Ungültige Zeilen (Steuerzeichen, Chat-Markup, fehlendes Ziel, leer oder über 255 Bytes) werden bei der neuen Auswahl übersprungen. Alte Pools bleiben sprachunabhängig und unverändert. `list` des jeweiligen AddOns enthält die Schlüssel der aktuellen Ausgabesprache und alte persönliche Schlüssel. Persönliche Ambient-/MusicRP-Poolverwaltung und Ergänzungsmodus folgen später.


## Historischer Quellstand: 0.2.3 (unveröffentlicht)

Sprachharmonisierung (RPAddOns #30): individuelle lokale Hilfe-, Status-, Debug-, Listen- und Fehlermeldungen nach Client-Sprache DE/EN/FR, einschließlich vorhandener Warn-/Fehlerpfade. Technische Kennungen, Befehlsgrammatik und RP-Ausgabesprache bleiben unabhängig. Keine Änderung an RP-Texten, Chatversand, Zaubererkennung, Makros oder SavedVariables. Quiet Login unverändert. Automatisierte Tests; Live-Abnahme offen.

## Historischer Quellstand: 0.2.2 (unveröffentlicht)

Quiet Login: optionaler, charakterbezogener Modus über RPChatMod; nur Login-Zeilen fremder Klassen werden unterdrückt. Ohne kompatibles RPChatMod, bei unbekannter Klasse oder deaktivierter Einstellung bleibt die Meldung sichtbar. Warnungen und Fehler bleiben immer sichtbar. Keine Änderungen an RP-Texten, Chatversand oder Makros. Live-Abnahme offen.

## Historischer Quellstand: 0.2.1 (unveröffentlicht)

Einheitliche lokale Lade-, Hilfe- und Statusmeldungen (RPAddOns #30). Eine Login-Zeile mit TOC-Version (moderne/Legacy-API, sonst ?), Klassenfarbe, geladen/inaktiv und tatsächlichem Hilfebefehl. DE/EN/FR für Login und gemeinsame Status-/Debug-Texte nach Client-Sprache; RP-Ausgabesprache unabhängig. Standalone-Helfer, keine neue Abhängigkeit oder Änderung an Chatversand, RP-Texten, SavedVariables oder Makros. Ältere individuelle Diagnose-/Fehlermeldungen bleiben in ihrer bisherigen Sprache. Prüfen im Live-Client steht aus.

## SchurkenRP

Version 0.2.0 – erste redaktionelle Inhaltswelle für WoW Forever (Interface 16001).

43 manuell aufrufbare RP-Schlüssel in deDE, enUS und frFR. Originale Sprachzeilen und /me-Emotes, neun Völker mit je drei Fähigkeitspools (Verstohlenheit, Finsterer Stoß, Vorbereitung) sowie Ambient, MusicRP (drei Originaltext-Pools), persönliche Texte pro Charakter und gemeinsame Konsolendiagnose. Alle 43 Fähigkeiten haben mindestens vier allgemeine Varianten je Sprache. Zielpools wurden ebenfalls erweitert. Die Rassenpools und Ambient-Texte sind ein erster Ausbau, keine vollständige Matrix.

Jeder vorhandene MusicRP-Pool enthält drei eigene Texte pro Sprache; Ambient wurde um zwei eigenständige Einträge pro Pool ergänzt. Die Zielgrößen der gesamten Inhaltswelle sind noch nicht erreicht.

## Installation

Den Ordner SchurkenRP nach Interface/AddOns/ kopieren, neu laden. RPChatMod ist optional für die gemeinsame Chatsprache.

```text
/srp help
/srp list
/srp chance 100
/srp cooldown 0
/srp ambient off
/srp SINISTER_STRIKE
```

Makrobeispiel (deDE; den Zaubernamen aus dem eigenen Zauberbuch übernehmen):

```text
#showtooltip Finsterer Stoß
/cast Finsterer Stoß
/srp SINISTER_STRIKE
```

Der Makrotext bestätigt keinen erfolgreichen Zauber. Es gibt keine automatische Ausgabe aus Zauberereignissen. Ambient-Timer merken nur Text vor; der nächste manuelle RP-Aufruf kann ihn ausgeben. Wer unbemerkt bleiben möchte, sollte bei Verstohlenheit, Verschwinden und Taschendiebstahl keine öffentlichen RP-Zeilen verwenden. Bei deaktivierter Textchance wird nichts gesendet.

Gifte und Blendungspulver sind manuelle Herstellungstexte, passive Talente (DETECT_TRAPS, SAFE_FALL, POISED) reine RP-Keys ohne Zauberzuordnung. SHANK und POISED sind neuere Forever-Einträge; ihre IDs werden hier nicht geraten. PICK_LOCK ist ebenfalls manuell. Referenzen: <https://questing.wiki/wow-forever/spells/rogue/> (Beta 1.60.1.70170) und <https://topbuilds.gg/wow-forever/rogue/spellbook/> (neuere Zauberbuchübersicht). Nur eigene RP-Texte, keine kopierten Beschreibungen.

RPChatMod-Registry, RPControlCenter und RPTextStudio unterstützen das AddOn; der Sammlungszeiger wird separat aktualisiert. Ingame-Abnahme ausstehend.

Code MPL-2.0; Texte CC BY-SA 4.0. Abgeleitete Programmdateien aus KriegerRP, Copyright (c) 2026 Hannes Weichselbaum; siehe NOTICE.
