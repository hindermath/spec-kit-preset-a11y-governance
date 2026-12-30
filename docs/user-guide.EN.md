# A11Y Governance – User guide

<!-- current-package: 0.4.9 -->

[Deutsch](user-guide.md) · [English overview](../README.EN.md) · [Technical reference](../README.md)

**v0.4.9** · [Release](https://github.com/hindermath/spec-kit-preset-a11y-governance/releases/tag/v0.4.9) · [Version notes v0.4.9](release-0.4.9-validation.md) · [Earlier record v0.4.5](release-0.4.5-validation.md)

[Start](#start) · [Example](#example) · [Terms](#terms) · [Roles](#routing) · [Troubleshooting](#help) · [Sources](#references)

<a id="start"></a>

## First steps

Check whether people can use the instructions and interface with different tools.

For first-year apprentices and above in all four IHK IT occupations. No Spec Kit experience is needed. A preset adds templates or rules to your project.

For IT specialists (application development, systems integration, data and process analysis, digital networking), IT systems electronics technicians, IT systems management trainees and digitalisation management trainees.

Open the root of your initialized Spec Kit project, the folder containing `.specify`. Check the path with `Get-Location` in PowerShell 7 or `pwd` in Bash.

Check the installation with these two terminal commands first. If the preset is missing, see [installation](../README.EN.md).

~~~text
specify preset info a11y-governance
specify preset resolve bilingual-content-check-template
~~~

Expect `info` to show `a11y-governance` at v0.4.9. `resolve` shows which source provides the template. Check that source before use. If it differs, check the project profile first.

<a id="example"></a>

## Worked example

The terminal shows an error only in red. Add text such as “Item number missing. Enter the number.” Check whether you can correct it with the keyboard. Record any pending tests with assistive technology.

Name CLI, documentation or UI, the audience and available assistive technology.

Example for your AI assistant chat. Replace sample paths and use only approved data.

~~~text
Use cli-a11y-review-template and bilingual-content-check-template for my status CLI. Plan docs/accessibility/status-review.md with keyboard, text and screen-reader checks; leave untested cases open.
~~~

**Check the result**

Applicable criteria, DE/EN content, actual tests and untested assistive technology remain traceable. No automatic AA claim.

Discuss open questions. Get the required approval before making changes or delivering work.

<a id="terms"></a>

## Terms and evidence

- **WCAG 2.2 AA:** Accessibility criteria; record applicable criteria and actual verification.
- **CEFR B2:** Target for understandable language, not an automatically awarded certificate.
- **Text alternative:** Equivalent important information in understandable text, not only colour or images.

A checksum (hash) helps you detect changes to a file. Keep the original evidence. Where used, `Applicable` means relevant, `N/A` needs a reason and `Open` means unresolved. Record who will follow up and what they should do.

<a id="routing"></a>

## Commands and roles

A role describes the type of task. The table shows the assignments in [model-routing.json](../model-routing.json).

| Command | Role |
|---|---|
| `speckit.specify` | `frontier-reasoning` |
| `speckit.plan` | `frontier-reasoning` |
| `speckit.tasks` | `frontier-reasoning` |

Installation leaves the model unchanged. Where roles overlap, the autonomous workflow uses the strongest required role. Priority orders templates. Even an access check can use quota and needs separate approval.

<a id="help"></a>

## Troubleshooting

No graphical UI does not mean no accessibility scope. CLI and documentation also face users. Mark unperformed screen-reader checks as open.

If a command is missing, compare the installed version with the package details. Ask your mentor if unsure. Keep the checks enabled.

The goals are clear language at CEFR B2 and the applicable WCAG 2.2 AA criteria. Check keyboard navigation and screen reader output. List any tests you could not perform.

<a id="references"></a>

## Sources and templates

- [`a11y-checklist-template`](../templates/a11y-checklist-template.md)
- [`bilingual-content-check-template`](../templates/bilingual-content-check-template.md)
- [`cli-a11y-review-template`](../templates/cli-a11y-review-template.md)
- [`a11y-evidence-template`](../templates/a11y-evidence-template.md)
- [`didactic-code-comment-check-template`](../templates/didactic-code-comment-check-template.md)

These names identify available starters; they are not an instruction to create every file. Reuse existing suitable evidence. JSON field names remain technical identifiers, not translated keys.

- [Manifest and prerequisites](../preset.yml)
- [Stable command-role contract](../model-routing.json)
- [Documentation scope, review and test limits](documentation-closeout.md)

## Interaction and recovery

For each interaction record focus, input, selection, actual action, feedback and recovery. Where applicable check resize and terminal restoration, reading order, language changes, destinations and return links in the final document. Separate automated checks, simulation, personal use and assistive technology. A score alone cannot establish conformance.

Environment · method · steps · expected · observed · evidence · gaps. An action differing from the selection or stale output after failure requires correction and retest.
