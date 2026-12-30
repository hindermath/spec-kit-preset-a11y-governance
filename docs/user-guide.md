# A11Y Governance – Anleitung

<!-- current-package: 0.4.9 -->

[English](user-guide.EN.md) · [Technische Referenz](../README.md)

**v0.4.9** · [Veröffentlichung](https://github.com/hindermath/spec-kit-preset-a11y-governance/releases/tag/v0.4.9) · [Versionshinweise v0.4.9](release-0.4.9-validation.md) · [Früherer Nachweis v0.4.5](release-0.4.5-validation.md)

[Start](#start) · [Beispiel](#example) · [Begriffe](#terms) · [Rollen](#routing) · [Fehlerhilfe](#help) · [Quellen](#references)

<a id="start"></a>

## Erste Schritte

Prüfe, ob Menschen die Anleitung und die Bedienoberfläche mit unterschiedlichen Hilfsmitteln nutzen können.

Ab dem ersten Ausbildungsjahr in allen vier IHK-IT-Berufen. Du brauchst keine Erfahrung mit Spec Kit. Ein Preset ergänzt dein Projekt um Vorlagen oder Regeln.

Für Fachinformatiker*innen (Anwendungsentwicklung, Systemintegration, Daten- und Prozessanalyse, Digitale Vernetzung), IT-System-Elektroniker*innen sowie Kaufleute für IT-System-Management und für Digitalisierungsmanagement.

Öffne den Hauptordner des mit Spec Kit eingerichteten Zielprojekts. Dort liegt `.specify`. Prüfe den Ordner mit `Get-Location` in PowerShell 7 oder `pwd` in Bash.

Prüfe zuerst die Installation mit den folgenden beiden Terminalbefehlen. Falls das Preset fehlt, lies die [Installationshinweise](../README.md#preset-start).

~~~text
specify preset info a11y-governance
specify preset resolve bilingual-content-check-template
~~~

`info` soll `a11y-governance` in Version v0.4.9 zeigen. `resolve` zeigt, aus welcher Quelle die Vorlage stammt. Prüfe diese Quelle vor der Nutzung. Bei Abweichungen kläre zuerst das Projektprofil.

<a id="example"></a>

## Praxisbeispiel

Das Terminal zeigt einen Fehler nur in Rot. Ergänze einen Text wie „Artikelnummer fehlt. Gib die Nummer ein.“ Prüfe mit der Tastatur, ob sich die Eingabe korrigieren lässt. Halte offene Tests mit Hilfsmitteln fest.

Nenne den Bedienweg, zum Beispiel die Befehlszeile (CLI), und die verfügbaren Hilfsmittel.

Beispiel für den Chat mit deinem KI-Assistenten. Ersetze Beispielpfade und nutze nur freigegebene Daten.

~~~text
Nutze cli-a11y-review-template und bilingual-content-check-template für meine Status-CLI. Plane docs/accessibility/status-review.md mit Tastatur-, Text- und Screenreader-Prüfungen; ungetestete Fälle offen lassen.
~~~

**Ergebnis prüfen**

Halte je Sprache fest, welche Kriterien du getestet hast und welche Hilfsmittel fehlen. Ein fehlerfreier automatischer Test allein reicht für die Abnahme nicht aus.

Besprich offene Fragen. Hole vor Änderungen oder einer Lieferung die nötige Freigabe ein.

<a id="terms"></a>

## Begriffe und Nachweise

- **WCAG 2.2 AA:** Barrierefreiheitskriterien; nur anwendbare und tatsächlich geprüfte Kriterien belegen.
- **CEFR B2:** Ziel für verständliche Sprache, kein automatisch ermitteltes Prüfsiegel.
- **Textalternative:** Dieselbe wichtige Information auch als verständlicher Text, nicht nur als Farbe oder Bild.

Eine Prüfsumme (Hash) hilft dir, Änderungen an einer Datei zu erkennen. Bewahre die ursprünglichen Belege auf. Wo diese Kürzel vorkommen, bedeutet `Applicable` „betrifft uns“, `N/A` „trifft aus diesem Grund nicht zu“ und `Open` „noch zu klären“. Halte bei offenen Fragen Zuständigkeit und nächsten Schritt fest.

<a id="routing"></a>

## Befehle und Rollen

Die Rolle beschreibt die Art der Aufgabe. Die Tabelle zeigt die Zuordnung in [model-routing.json](../model-routing.json).

| Befehl | Rolle |
|---|---|
| `speckit.specify` | `frontier-reasoning` |
| `speckit.plan` | `frontier-reasoning` |
| `speckit.tasks` | `frontier-reasoning` |

Die Installation wechselt kein Modell. Treffen mehrere Vorgaben zusammen, beachtet der autonome Ablauf die stärkste erforderliche Rolle. Die Priorität regelt die Reihenfolge der Vorlagen. Auch ein reiner Zugriffstest kann Kontingent verbrauchen und braucht eine eigene Freigabe.

<a id="help"></a>

## Fehlerhilfe

Prüfe auch Anleitungen und Terminalausgaben. Halte fehlende Tests mit Vorleseprogrammen als offen fest.

Fehlt ein Befehl, vergleiche die installierte Version mit der Paketbeschreibung. Frage bei Unklarheiten deine Betreuung. Lass die Prüfungen eingeschaltet.

Ziele sind verständliche Sprache auf CEFR B2 und die anwendbaren Kriterien der WCAG 2.2 AA. Prüfe die Tastaturbedienung und die Ausgabe mit einem Vorleseprogramm. Halte fest, was du noch nicht testen konntest.

<a id="references"></a>

## Quellen und Vorlagen

- [`a11y-checklist-template`](../templates/a11y-checklist-template.md)
- [`bilingual-content-check-template`](../templates/bilingual-content-check-template.md)
- [`cli-a11y-review-template`](../templates/cli-a11y-review-template.md)
- [`a11y-evidence-template`](../templates/a11y-evidence-template.md)
- [`didactic-code-comment-check-template`](../templates/didactic-code-comment-check-template.md)

Wähle die Vorlage, die du für deine Aufgabe brauchst. Nutze vorhandene Belege, wenn sie passen. JSON-Feldnamen bleiben technische Bezeichner, keine zu übersetzenden Schlüssel.

- [Manifest und Voraussetzungen](../preset.yml)
- [Zuordnung der Befehle zu Rollen](../model-routing.json)
- [Dokumentationsumfang, Sichtung und Prüfgrenzen](documentation-closeout.md)

## Bedienung und Fehlerkorrektur

Prüfe je Bedienweg Fokus, Eingabe, Auswahl, ausgelöste Aktion, Rückmeldung und Korrektur. Erfasse je nach Oberfläche Größenänderung und Rückkehr zum Terminal sowie Lesereihenfolge, Sprachwechsel, Sprungziel und Rückweg im fertigen Dokument. Trenne automatische Prüfung, Simulation, persönliche Bedienung und Hilfsmittel. Ein Werkzeugwert allein belegt keine Konformität.

Umgebung · Methode · Schritte · Erwartung · Beobachtung · Beleg · offene Prüfung. Bei abweichender Aktion oder veraltetem Ergebnis nach einem Fehler den Ablauf korrigieren und erneut prüfen.
