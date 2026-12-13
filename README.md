# TCM-Kompass

Deutschsprachiger Lernatlas zum Selbststudium der traditionellen chinesischen Medizin. Version 0.1 ist ein eigenständiger, responsiver HTML-Prototyp ohne externe Bibliotheken.

## Start
Repository herunterladen oder klonen. `index.html` in einem aktuellen Browser öffnen. Für lokale Entwicklung optional `python -m http.server 8000` aus dem Projektordner starten und http://localhost:8000 öffnen. Die App ist noch nicht öffentlich als Website bereitgestellt.

## Funktionen
- Sechs Beispielsteckbriefe mit Kürzeln, Namen, Meridianen und schematischen Körperregionsbildern
- Suche, Meridianfilter, Detaildialog, lokale Favoriten
- Getrennte Abschnitte für traditionelle Einordnung und wissenschaftliche Evidenz
- Medienmodell mit Illustrationen und freigegebenen Bildern; Videoelement mit Untertiteln und Transkript vorbereitet
- Keine externen Konten, keine Tracker, keine Gesundheitsdaten

## Inhaltsqualität
Die Inhalte haben Entwurfsstatus. Die Original-SVG-Grafiken sind illustrative Platzhalter für Körperregionen und markieren keine exakten Punktpositionen. Sie sind keine geprüften anatomischen Abbildungen. Keine Anleitung zur Nadelakupunktur oder eigenständigen Behandlung. Medizinische Inhalte und Medien müssen fachlich sowie hinsichtlich Urheberrecht und Lizenz geprüft werden. Keine erfundenen Quellen. Wissenschaftliche Evidenz und traditionelle Modelle klar getrennt halten.

Allgemeine Sicherheits- und Evidenzinformationen: https://www.nccih.nih.gov/health/acupuncture-effectiveness-and-safety

## Roadmap
1. Grundgerüst und Medienmodell (0.1)
2. Geprüfte, lizenzierte Lernbilder und redaktioneller Freigabeworkflow
3. Auslagerung der Inhalte in validierte JSON-Dateien, später Datenbank
4. Lernkarten und Wissensquiz
5. Geprüfte Erklärvideos zu Theorie, Anatomie und Forschung mit Untertiteln
6. Quellenbasierter KI-Lernassistent und installierbare PWA

## Manuelle Abnahmetests
- Sechs Karten beim Start, Suche nach Hegu bzw. LI 4 ergibt einen Treffer.
- Meridianfilter begrenzt die Liste; kombinierte Filter funktionieren.
- Nicht passende Suche zeigt eine Leermeldung.
- Steckbrief öffnet sich und schließt über Schaltfläche oder Escape.
- Favoriten lassen sich speichern, filtern und entfernen; nach Neuladen bleiben sie im selben Browser erhalten, sofern lokale Speicherung verfügbar ist.
- Bei 375 px Breite entsteht kein horizontaler Seitenüberlauf.
- Nicht freigegebene Videos werden nicht dargestellt; es gibt keinen automatischen Videostart.
- Bilder haben eine zugängliche Beschreibung.

Der vollständige Browser-Abnahmetest ist noch ausstehend.

## Aktualisierung 0.1.1 – deutschsprachige Punktbilder
Die Karten und Steckbriefe unterscheiden ausdrücklich zwischen Regionsplatzhaltern und freigegebenen Punktabbildungen. Die Bildgalerie unterstützt mehrere Bilder je Punkt, eine vergrößerbare Ansicht im neuen Browser-Tab sowie deutsche Bildtexte, Quellenlink, Lizenz und Prüfdatum. Nur Medien mit status=approved, language=de, passender pointId, pointMarked=true und vollständigen erforderlichen Metadaten werden als Punktbild angezeigt. Die Metadatenprüfung ersetzt keine menschliche Prüfung. Alle sechs Beispielpunkte warten noch auf lizenzierte, fachlich geprüfte Fachabbildungen. Videos müssen als deutschsprachig gekennzeichnet sein und deutsche Untertitel aufweisen. Keine Behandlungshinweise.


## Aktualisierung 0.1.2 – Anatomie-Lernbilder
Die neue Sektion enthält zehn gemeinfreie historische Referenztafeln aus Gray’s Anatomy (Henry Vandyke Carter, Ausgabe 1918), deutsche Bildtitel und Beschreibungen, Originalquellen, Rechtestatus und Filter nach Körperregion. Die Originalbilder werden erst nach Nutzerklick extern geladen; ein Ladefehler wird angezeigt. 14 Offline-Lernkarten wiederholen alle 361 internationalen Kürzel. Das sind keine individuellen anatomischen Punktabbildungen; die vorhandene medizinische Freigabesperre bleibt bestehen. Keine neuen Punktkoordinaten oder Behandlungsanleitungen.

Teststatus: Der separate hochgeladene Beta-4-Prototyp wurde im Chromium-Test mit 10 Referenzen, 14 Gruppen, 361 Kürzeln, Filterung, Ausblenden und simulierten Netzwerkfehlern geprüft. Die GitHub-Fassung basiert auf der älteren 0.1.1 und wurde noch nicht im Browser abgenommen. Ein realer Abruf der Originalbilddateien war in der Testumgebung nicht möglich. Menschliche Fachprüfung und vollständige Einzelpunktbilder bleiben offen.
