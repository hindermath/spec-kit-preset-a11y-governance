# a11y-governance v0.4.8

DE: Kandidat auf Grundlage von v0.4.7. Die Veröffentlichung und Archivprüfung stehen aus. Die bisherige Freigabe gilt nur für die dort geprüfte Fassung.

EN: Candidate based on v0.4.7. Publication and archive verification are pending. Prior approval covers only the revision examined.

## Bedienung und Fehlerkorrektur / Interaction and recovery

DE: Prüfe je Bedienweg Fokus, Eingabe, Auswahl, ausgelöste Aktion, Rückmeldung und Korrektur. Erfasse je nach Oberfläche Größenänderung und Rückkehr zum Terminal sowie Lesereihenfolge, Sprachwechsel, Sprungziel und Rückweg im fertigen Dokument. Trenne automatische Prüfung, Simulation, persönliche Bedienung und Hilfsmittel. Ein Werkzeugwert allein belegt keine Konformität.

EN: For each interaction record focus, input, selection, actual action, feedback and recovery. Where applicable check resize and terminal restoration, reading order, language changes, destinations and return links in the final document. Separate automated checks, simulation, personal use and assistive technology. A score alone cannot establish conformance.

- [ ] DE: Umgebung · Methode · Schritte · Erwartung · Beobachtung · Beleg · offene Prüfung. Bei abweichender Aktion oder veraltetem Ergebnis nach einem Fehler den Ablauf korrigieren und erneut prüfen.
- [ ] EN: Environment · method · steps · expected · observed · evidence · gaps. An action differing from the selection or stale output after failure requires correction and retest.

## Prüfung / Verification

DE: Prüfe `tests/test-documentation-closeout.ps1` und die Paketprüfungen im PR am jeweiligen Commit. Die Textprüfung belegt die ausgelieferten Anweisungen. Eine Prüfung am Produkt, manuelle Bedienung und Plattformfreigaben benötigen eigene Nachweise.

EN: Check `tests/test-documentation-closeout.ps1` and the package checks on the PR commit. Text checks cover the shipped instructions. Product behavior, manual use and platform acceptance require their own evidence.

Documentation Impact = UpdateRequired
