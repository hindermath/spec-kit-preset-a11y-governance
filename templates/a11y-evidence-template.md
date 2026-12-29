# Accessibility Evidence

## Spec-Kit Run Evidence

- Feature / Spec ID:
- Spec-Kit phase: [specify / plan / tasks / implement / review / release]
- Branch / commit / PR:
- Run date:
- Evidence owner:
- Reviewer:
- Standards / criteria checked: WCAG 2.2 Level AA, accessibility evidence, bilingual DE/EN delivery, CEFR B2 readability, didactic inline-comment governance
- Decision: [Applicable / N/A / Open]
- Evidence path:
- N/A rationale, if not applicable:
- Open follow-up owner and trigger:
- Re-evaluation trigger:
- Certification-readiness note: Use this record to document accessibility applicability, concrete WCAG success criteria, test method, assistive-technology context, and justified N/A decisions.

## Audit Evidence Matrix

| Checkpoint / control reference | Applicability | Evidence produced or linked | Result | Residual risk / rationale |
| --- | --- | --- | --- | --- |
| Spec-Kit run scope is identified | [Applicable / N/A / Open] | | [OK / Open / N/A] | |
| Standard-specific criteria are mapped | [Applicable / N/A / Open] | | [OK / Open / N/A] | |
| Evidence artefact path is recorded | [Applicable / N/A / Open] | | [OK / Open / N/A] | |
| N/A decisions are justified | [Applicable / N/A / Open] | | [OK / Open / N/A] | |
| Open findings have owner and trigger | [Applicable / N/A / Open] | | [OK / Open / N/A] | |

## Scope

- Feature or document:
- Reviewer:
- Date:
- Released version(s) covered:

## Artefacts Reviewed

- CLI:
- Documentation:
- HTML or UI:
- Generated templates:
- Error messages and logs:
- Changelog and release notes:

## Evidence by Pillar

### WCAG 2.2 Level AA

- Perceivable checks applied (1.x):
- Operable checks applied (2.x):
- Understandable checks applied (3.x):
- Robust checks applied (4.x):
- Tooling used (axe, Lighthouse, manual screen-reader pass, …):

### Keyboard, Screen Reader, Braille

- Keyboard-only walkthrough completed:
- Screen reader walkthrough (which: VoiceOver / NVDA / Orca):
- Braille display checked:

### Text-Mode and CLI

- Plain ASCII output verified:
- `NO_COLOR=1` / `TERM=dumb` verified:
- ASCII box-drawing tables checked for equal row width:

### Bilingual Delivery

- DE first, EN second confirmed:
- Bilingual `DE / EN` headings (or `*.EN.md` companion) verified:
- German orthography verified (umlauts and `ß`, no ASCII fallbacks):
- CEFR-B2 readability pass completed:

### Code Blocks and Diagrams

- All code blocks carry a language tag:
- ASCII diagrams have DE-first / EN-second explanations:
- Meaningful images have alt text:

## Cross-References

- Accessibility checklist entry:
- Bilingual content check entry:
- CLI accessibility review entry:

## Follow-Up

- Open issues:
- Required fixes and owners:
- Re-review trigger (date, release, scope change):

## Bedienung und Fehlerkorrektur / Interaction and recovery

DE: Prüfe je Bedienweg Fokus, Eingabe, Auswahl, ausgelöste Aktion, Rückmeldung und Korrektur. Erfasse je nach Oberfläche Größenänderung und Rückkehr zum Terminal sowie Lesereihenfolge, Sprachwechsel, Sprungziel und Rückweg im fertigen Dokument. Trenne automatische Prüfung, Simulation, persönliche Bedienung und Hilfsmittel. Ein Werkzeugwert allein belegt keine Konformität.

EN: For each interaction record focus, input, selection, actual action, feedback and recovery. Where applicable check resize and terminal restoration, reading order, language changes, destinations and return links in the final document. Separate automated checks, simulation, personal use and assistive technology. A score alone cannot establish conformance.

- [ ] DE: Umgebung · Methode · Schritte · Erwartung · Beobachtung · Beleg · offene Prüfung. Bei abweichender Aktion oder veraltetem Ergebnis nach einem Fehler den Ablauf korrigieren und erneut prüfen.
- [ ] EN: Environment · method · steps · expected · observed · evidence · gaps. An action differing from the selection or stale output after failure requires correction and retest.

## Getrennte Prüfergebnisse / Separate results

DE: Führe je Ausgabe vier eigene Nachweise. Prüfe erst eine vollständige Bedienaufgabe mit
Fehlerkorrektur, dann Tastaturzugang, Fokus und Rückkehr. Prüfe anschließend Überschriften,
Lesereihenfolge, Sprachen und Alternativtexte. Teste zuletzt mit konkreter Assistenztechnik.
Nenne pro Prüfung Artefakt, Plattform, Hilfsmittelversion, Bedienfolge, Soll, Ist und
Grenze. Fehlende Praxisprüfung bleibt offen. Ein Werkzeugwert allein bestätigt keine
Konformität.

EN: Keep four records per output. Exercise a complete user task with recovery, then keyboard
access, focus and exit. Check headings, reading order, languages and text alternatives.
Finally test with actual assistive technology. Record artifact, platform, tool version,
actions, expected and actual results and limits per check. Missing practical tests stay
open. A tool score alone cannot establish compliance.

## Nutzungshilfe / Reader help

DE: Nutzbare Oberflächen und verständliche zweisprachige Dokumentation von Anfang an einplanen. Diese Vorlage ist ein auszufüllender Starter, kein bestandener Nachweis. Vorhandene passende Evidence weiterverwenden.
Die bestehenden technischen Feldnamen und Statuswerte nicht übersetzen oder
nur zum Bestehen eines Tests verändern. Einführung, Begriffe, Beispiel,
Ergebnis und Fehlerhilfe stehen im [deutschen Leserpfad](https://github.com/hindermath/spec-kit-preset-a11y-governance/blob/main/docs/user-guide.md).

EN: Plan usable interfaces and understandable bilingual documentation from the start. This template is a starter to complete, not passed evidence. Reuse suitable existing evidence.
Keep technical field names and states unchanged; never alter them just to pass.
See the [English reader path](https://github.com/hindermath/spec-kit-preset-a11y-governance/blob/main/docs/user-guide.EN.md)
for introduction, terms, example, result and troubleshooting.
