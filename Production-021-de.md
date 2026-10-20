# Aktuell akzeptierte Produktivversion — T70 · 2026-10-21

Document ID: HWI4U-WIKI-PRODUCTION-021 · Version: 1 · 2026-10-21

Der Benutzer verlangte die Übernahme der aktuellen TEST-Version. Produktiv ist jetzt **HWI4U0.21.0** ausgewählt, exakte Version `270e8dab58c05fd2ecea678d8b46e5afbd0287cb4dcd0b4407e574a540e87834`, Zielschema **26**. Kandidat und aktueller TEST-Startbeleg stimmten überein; alle **191 Promotionstests** bestanden. Geprüfte Vollsicherung und isolierte Migrationsprobe bewahrten alle ursprünglichen Werte. Nur Software/Migrationen übernommen; Datenbankbytes beider Umgebungen und TEST-Auswahl unverändert. TEST-Einträge, Tags, Modellprofile und Einstellungen wurden nicht kopiert.

Produktiv normal öffnen oder im laufenden Client **Update anwenden** wählen. Bestehende Fenster bleiben bis zum verwalteten Neustart gebunden. Speichern/Verwerfen/Weiterbearbeiten bleibt erhalten. Vor geordneter Migration auf Schema26 erstellt der Updater eine geprüfte Vollsicherung; Sperren verschieben sicher. Keine Migration hinter laufendem Client. Unveränderliche0.18.0 bleibt erhalten, darf Schema26 aber nicht öffnen: zur Rückkehr kompatible Vollsicherung in neues Verzeichnis wiederherstellen. Lokale Sicherungen sind kein unabhängiger externer Schutz.

Enthalten: Namensvorschläge/Tags; Basis/Details und Anzeige/Bearbeiten; feste Speichern/Verwerfen-Position; einklappbare Lebenszyklusdaten; klassische linksbündige Menüs; sichtbare Quellenpflicht; externe Sprachkataloge und Prüfoptimierung. Lokale Bereitstellung führt keine GitHub-Zweige zusammen und installiert keinen anderen PC. Separater Windows-main-Fix PR63 ist nicht Teil dieses Kandidaten. Ältere Versionsstatusabschnitte sind historisch und durch diesen Abschnitt ersetzt.

[CI](https://github.com/aniziusz/hwi4u/actions/runs/39466803564) · [Source](https://github.com/aniziusz/hwi4u/tree/d57b1478c3bc01210b29ec5eacc4cd762f94ae69)
