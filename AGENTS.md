# AGENTS.md — Entwicklungsagent TCM-Kompass

## Mission
Baue einen deutschsprachigen, zugänglichen Lernatlas. Entwickle in kleinen überprüfbaren Schritten. Die App ist Bildung, nicht Behandlung.

## Arbeitsweise
- README und vorhandenen Code prüfen; Änderungen in einem separaten Branch entwickeln und per Pull Request prüfen lassen.
- Keine Geheimnisse, API-Schlüssel, Gesundheitsdaten oder personenbezogenen Daten einchecken.
- Für jede Änderung Tests und bekannte Einschränkungen dokumentieren. Unausgeführte Tests nicht als bestanden markieren.
- Bestehende Such-, Filter-, Favoriten- und Medienfunktionen erhalten.

## Datenmodell
Jeder Punkt: stabile ID, deutsches Kürzel, Pinyin, chinesischer Name, Meridian, grobe Region, Entwurfs-/Freigabestatus, traditionelle Einordnung, Evidenzeinordnung, Quellen, Medien.
Medien: Typ, Titel, Pfad, Alternativtext, Urheber, Lizenz, Quellenangabe, Freigabestatus, Version und Prüfdatum. Videos zusätzlich: Untertitel (WebVTT), Transkript, Dauer und Sprache. Das derzeitige In-Memory-Modell ist zu einem validierten Schema auszubauen.

## Fachliche und redaktionelle Regeln
- Keine medizinischen Heilversprechen, keine Dosierungen, keine Stichanleitungen, keine Anleitung zur Selbstbehandlung.
- Traditionelle Konzepte nicht als wissenschaftlich nachgewiesene Anatomie darstellen.
- Wissenschaftliche Aussagen nur mit überprüfbaren Quellen, Bewertung der Evidenz und Quellenstand.
- Keine KI-Grafik als fachlich geprüfte Anatomie ausgeben.
- Nur Medien mit geklärter Lizenz und menschlicher Fachfreigabe als Fachinhalt veröffentlichen.
- Ungeprüfte Schemata ausdrücklich kennzeichnen; Videos ohne Freigabe und Untertitel nicht ausspielen.
- Keine Aufnahmen identifizierbarer Personen ohne dokumentierte Berechtigung.
- Redaktionelle Freigabe ist eine menschliche Entscheidung; KI kann nur vorbereiten.

## Nächster Auftrag (0.2)
1. Punktdaten aus index.html auslagern und validieren.
2. Medienobjekte samt Rechte- und Prüfstatus als JSON-Schema definieren.
3. Galerie mit Bildbeschreibung, Quellen, Lizenz und Zoom implementieren; keine exakten Anleitungen zur Selbstanwendung.
4. Zugängliche Videoansicht mit Untertiteln, Transkript und Freigabeprüfung testen.
5. Automatisierte Tests für Suche, Filter, Favoriten und Medienfreigabe ergänzen.
6. Ergebnis als Pull Request mit Testprotokoll und offenen Punkten zur Prüfung vorlegen.

## Verbindlicher Medienstandard (Deutsch)
- Fachabbildungen müssen den beschriebenen Punkt eindeutig identifizieren und eine deutschsprachige Beschriftung sowie eine deutsche Bildbeschreibung enthalten. Deutsches und internationales Kürzel, Pinyin und Schriftzeichen ergänzen.
- Einheitliche Punktkennzeichnung und Legende; keine erfundenen Punktpositionen. Abbildungen dienen dem theoretischen Lernen, enthalten keine Stichanleitungen, Einstichtiefen oder Selbstbehandlungsschritte.
- Bildgalerie pro Punkt: mehrere fachlich geprüfte Ansichten; jeder Eintrag benötigt pointId, pointMarked=true, language=de, title, alt, description, credit, license, sourceUrl, reviewedAt, src und status=approved. Die fachliche Freigabe und Lizenzklärung sind vor Eintragung zwingend, die technische Prüfung prüft nur Metadaten.
- Fehlt ein freigegebenes Bild, den bisherigen Regionsentwurf ausdrücklich als Platzhalter ausweisen. Keine unüberprüften Bilder nachträglich als Fachbilder kennzeichnen.
- Videos in deutscher Sprache mit deutschen Untertiteln und Transkript, fachliche Freigabe sowie Nutzungsrechte erforderlich. Keine praktischen Nadelanleitungen.

## Verbindliches Ausgabeformat
Bei jedem Entwicklungsschritt eine eigenständige dynamische HTML5-Datei als direkt herunterladbaren, lokal im Browser nutzbaren Prototyp bereitstellen. Deutschsprachig, responsive, mit eingebettetem CSS und JavaScript; möglichst offline nutzbar. Externe Medien und deren Verfügbarkeit transparent kennzeichnen. Versionsnummer und Teststatus dokumentieren. PDF oder Screenshots sind kein Ersatz für die interaktive HTML-Datei.
