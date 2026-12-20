# Readme

## Aktueller Quellstand: 0.2.3 (unveröffentlicht)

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
