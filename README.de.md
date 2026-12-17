# Simple Christmas Scheduler

Eine Home-Assistant-Integration zum Planen saisonaler Beleuchtung. Sie
unterstützt einzelne Geräte und Gerätegruppen, mehrere benannte Zeitfenster,
feste Uhrzeiten und Sonnenaufgang/-untergang mit optionalem Versatz.

## Installation mit HACS

Dieses Repository ist noch nicht im HACS-Standardverzeichnis verfügbar. Füge
es als benutzerdefiniertes Repository hinzu:

1. Öffne in Home Assistant **HACS → Integrationen → ⋮ → Benutzerdefinierte
   Repositories**.
2. Gib `https://github.com/mythico007/HA-Simple-Christmas-Scheduler` ein.
3. Wähle als Kategorie **Integration** und füge das Repository hinzu.
4. Installiere **Simple Christmas Scheduler** und starte Home Assistant neu.
5. Öffne **Einstellungen → Geräte & Dienste → Integration hinzufügen** und
   wähle **Simple Christmas Scheduler**.

## Verwendung

Nach dem Hinzufügen findest du die Zeitplanverwaltung in den Optionen des
Integrations-Eintrags. Dort lassen sich Einzel- und Gruppenzeitpläne,
Zeitfenster und Vorlagen verwalten. Zeitpläne können Geräte anhand fester
Uhrzeiten oder Sonnenereignissen schalten. Die Integration benötigt keine
zusätzlichen Python-Pakete; für Sonnenereignisse wird die Home-Assistant-
Integration **Sun** benötigt.

In der Lovelace-Zeitplananzeige werden Sonnenzeiten als tatsächliche Uhrzeit
im Format `HH:MM:SS` dargestellt, ohne Sonnenbezeichnung oder Versatz in
Klammern. Das vorangestellte Zeichen `›` kennzeichnet einen Termin am nächsten
Tag. Diese Markierung ist sprachunabhängig.

## Migration von 1.x

Version 2.0 verwendet die neue Integrations-Domain
`simple_christmas_scheduler`. Erstelle vor dem Wechsel ein Home-Assistant-
Backup, entferne den bisherigen Integrations-Eintrag und installiere die
Integration mit dem neuen Ordner `custom_components/simple_christmas_scheduler`
erneut. Entferne den alten Ordner `custom_components/christmas_scheduler`, falls
er nach dem Wechsel noch vorhanden ist. Danach kannst du die Integration wie
zuvor hinzufügen. Die Zeitpläne bleiben im bisherigen Speicher erhalten. Durch
den Domain-Wechsel ändern sich Entity-IDs; manuell konfigurierte Dashboards und
Automationen müssen gegebenenfalls angepasst werden.

Eine optionale Dashboard-Karte liegt unter
[`custom_components/simple_christmas_scheduler/lovelace.yaml`](custom_components/simple_christmas_scheduler/lovelace.yaml).
Kopiere ihren Inhalt in ein Lovelace-Dashboard. Die Karte verwendet
**Auto-Entities**, das separat über HACS im Bereich **Frontend** installiert
werden muss.

![Screenshot der Lovelace-Karte von Simple Christmas Scheduler](docs/images/lovelace_screenshots.png)

Weitere Anforderungen und Hinweise stehen in
[REQUIREMENTS.de.md](REQUIREMENTS.de.md); Änderungen je Version in
[CHANGELOG.de.md](CHANGELOG.de.md).

Fehler und Funktionswünsche kannst du im
[GitHub-Issue-Tracker](https://github.com/mythico007/HA-Simple-Christmas-Scheduler/issues)
melden.
