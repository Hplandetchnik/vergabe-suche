# Taegliche Ausschreibungssuche fuer das Vergabe-Cockpit

Dieses Paket sucht taeglich automatisch in offenen, oeffentlichen Feeds nach passenden Ausschreibungen und schreibt Treffer in funde.json. Das Vergabe-Cockpit liest diese Datei bei jedem Oeffnen und traegt neue Treffer automatisch mit Banner-Hinweis ein.

## Zwei Quellen, zwei Wege - bewusst kombiniert

Nach Pruefung mehrerer Vergabeplattformen fuer Schleswig-Holstein gilt:

- TED (EU-Amtsblatt) bietet echte, offene RSS-Feeds ohne Login - hier automatisiert ueber dieses Skript. Enthaelt allerdings nur Vergaben oberhalb der EU-Schwellenwerte (meist groessere Auftraege/Lose), EU-weit - das Skript filtert unten auf "Germany".
- e-vergabe.SH (groesste Vergabestelle Schleswig-Holsteins) und aumass eVergabe SH bieten kein RSS und keine URL-basierte Suche - automatisiertes Auslesen ist dort technisch nicht sinnvoll moeglich, ohne eine vollstaendige Browser-Automatisierung zu bauen.
- evergabe.de hat ebenfalls kein RSS, aber eine eigene kostenlose E-Mail-Benachrichtigung bei gespeicherten Suchen - dafuer lohnt sich kein Skript, sondern einfach dort ein kostenloses Konto anlegen, Suchbegriffe hinterlegen (z. B. "Erdbau", "Landschaftsbau", "Baumfaellung", "Transport") und Benachrichtigung aktivieren. Diese Treffer dann von Hand (oder per Copy-Paste an Claude) ueber den Import-Bereich ins Cockpit uebernehmen.

## Was hier bewusst NICHT gemacht wird

- Kein Login bei AI Vergabe oder anderen kostenpflichtigen Portalen. Automatisiertes Auslesen eines Accounts wuerde vermutlich gegen dessen Nutzungsbedingungen verstossen.
- Kein automatisches Eintragen der Angebotsfrist bei TED-Treffern - der RSS-Feed liefert nur Titel/Beschreibung/Link, die genaue Frist muss nach Sichtung eines Treffers im Cockpit von Hand ergaenzt werden.

## Einrichtung (einmalig)

1. GitHub-Account anlegen, falls noch nicht vorhanden (kostenlos, github.com).
2. Ein neues, oeffentliches Repository erstellen, z. B. vergabe-suche. Oeffentlich deshalb, weil das Cockpit die Ergebnisdatei ohne Login abrufen soll - es stehen dort nur Titel/Beschreibungen oeffentlicher Ausschreibungen drin, keine sensiblen Daten.
3. Die Dateien search_tenders.py und .github/workflows/taegliche-suche.yml in das Repository hochladen.
4. Die TED-Feeds in search_tenders.py sind bereits eingetragen und einsatzbereit. Optional weitere Feeds ergaenzen, falls ihr welche findet.
5. Im Repository unter Settings, Actions, General, Workflow permissions die Option "Read and write permissions" aktivieren (damit der taegliche Lauf funde.json committen darf).
6. Fertig - der Workflow laeuft ab jetzt taeglich automatisch. Manuell testen: Reiter Actions im Repository, "Taegliche Ausschreibungssuche", "Run workflow".

## Verbindung zum Cockpit

Nach dem ersten Lauf liegt die Ergebnisdatei unter einer URL wie:

https://raw.githubusercontent.com/Hplandetchnik/vergabe-suche/main/funde.json

Diese URL im Vergabe-Cockpit unter Firmenprofil, Automatisierte Suche eintragen. Das Cockpit ruft sie bei jedem Oeffnen ab und traegt neue Treffer automatisch ein (Duplikate werden erkannt und uebersprungen).

## Wartung

- Feeds aendern sich gelegentlich (URL-Struktur, Portal-Relaunch) - wenn seit laengerem keine Treffer mehr kommen, FEEDS in search_tenders.py pruefen.
- Die grobe Zuordnung zu Leistungsarten erfolgt ueber Stichwort-Suche in CATEGORY_KEYWORDS - Fehlzuordnungen im Cockpit einfach korrigieren.
- Regelmaessig bei evergabe.de reinschauen bzw. die E-Mail-Benachrichtigung dort als zweite, komplementaere Quelle nutzen - das deckt die kleineren, regionalen Ausschreibungen ab, die TED nicht erfasst.
