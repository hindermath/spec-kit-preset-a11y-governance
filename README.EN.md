# A11Y Governance

[Deutsch](README.md) · [User guide](docs/user-guide.EN.md) · [Technical reference](README.md#technische-referenz--technical-reference)

Check whether people can use the instructions and interface with different tools.

## Before you start

Use a project already set up with Spec Kit `>=0.8.0`. Open the folder containing `.specify`. Check the path with `Get-Location` in PowerShell 7 or `pwd` in Bash.

Run `specify preset list`. If the preset is present, check its version with `specify preset info a11y-governance`. This guide covers **v0.4.8**. If your project uses a different version, check with your team before updating.

## Installation

If the preset is missing, check the [installation instructions and alternatives](README.md#preset-install), the [requirements](preset.yml), the project rules and the approved archive first. Use the following command once, with permission, in PowerShell 7 or Bash. Priority 40 controls how Spec Kit combines templates.

```text
specify preset add --from https://github.com/hindermath/spec-kit-preset-a11y-governance/archive/refs/tags/v0.4.8.zip --priority 40
```

[Verify the installed version and template](docs/user-guide.EN.md#start). If the selected source differs from the one you expect, [check the installation](docs/user-guide.EN.md#help) before continuing.

## Example

The terminal shows an error only in red. Add text such as “Item number missing. Enter the number.” Check whether you can correct it with the keyboard. Record any pending tests with assistive technology.

[Try the worked example](docs/user-guide.EN.md#example) · [Check commands and roles](docs/user-guide.EN.md#routing)

[Release](https://github.com/hindermath/spec-kit-preset-a11y-governance/releases/tag/v0.4.8) · [Version notes v0.4.8](docs/release-0.4.8-validation.md) · [Earlier record v0.4.5](docs/release-0.4.5-validation.md)
