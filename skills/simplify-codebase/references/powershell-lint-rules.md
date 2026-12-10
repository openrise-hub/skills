# Strict AI-Guardrail Linting Rules (PowerShell / PSScriptAnalyzer)

Apply strict runtime modes and **PSScriptAnalyzer** rules across all `.ps1` and `.psm1` files so scripts fail closed, avoid command injection, and remain readable and testable.

## Core Rule Set (`PSScriptAnalyzerSettings.psd1`)

```powershell
@{
    Severity = @('Error', 'Warning')
    ExcludeRules = @()
    Rules = @{
        PSAvoidUsingInvokeExpression = @{ Enable = $true }
        PSAvoidUsingPlainTextForPassword = @{ Enable = $true }
        PSAvoidUsingConvertToSecureStringWithPlainText = @{ Enable = $true }
        PSAvoidGlobalVars = @{ Enable = $true }
        PSAvoidUsingCmdletAliases = @{ Enable = $true }
        PSAvoidUsingPositionalParameters = @{ Enable = $true }
        PSAvoidUsingWriteHost = @{ Enable = $true }
        PSUseDeclaredVarsMoreThanAssignments = @{ Enable = $true }
        PSUseShouldProcessForStateChangingFunctions = @{ Enable = $true }
        PSUseApprovedVerbs = @{ Enable = $true }
        PSUseOutputTypeCorrectly = @{ Enable = $true }
    }
}
```

## Best Practices & Safety Invariants

- **Strict execution header:** Begin scripts with `Set-StrictMode -Version Latest` and `$ErrorActionPreference = 'Stop'` so undefined variables and silent failures become immediate errors.
- **Typed parameters & validation:** Use `[CmdletBinding()]` with explicit parameter types and `[ValidateSet(...)]` / `[ValidateNotNullOrEmpty()]` attributes at function boundaries.
- **Zero injection hazards:** Never pass untrusted strings to `Invoke-Expression` (`iex`); use call operator `&` with explicit argument arrays instead.
- **Safe destructive operations:** Guard state-changing or destructive commands with `[CmdletBinding(SupportsShouldProcess)]` and `$PSCmdlet.ShouldProcess(...)`.

## Verification Commands

```powershell
Invoke-ScriptAnalyzer -Path . -Recurse -Settings ./PSScriptAnalyzerSettings.psd1 -EnableExit
Invoke-Pester -CI
```
