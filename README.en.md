# CmdDock — command launcher widget

[简体中文](README.md)

Windows 11 widget board shortcuts plus WinUI 3 management app. Supports small/medium/large widgets, PowerShell/CMD/WSL/EXE/URL engines, foreground or captured-output execution, optional elevation and confirmation for risky actions, Fluent appearance and presets. Store submission and security review are not established just by source.

## First safe command
Windows 11 with .NET 8 and Windows App SDK/Windows SDK 10.0.26100 build environment. Install a properly signed MSIX or use local dev identity. Open the management app, create a standard-user PowerShell Get-Date shortcut and run to see date/success status. Open Win+W, use add/pin CmdDock, check widget size and trigger the same command. Never execute unknown scripts as administrator. Confirm dangerous cleanup or restart; if widget missing check installed package identity, signing and registration (repo registration scripts) rather than bypassing checks.

```powershell
dotnet build cmddock.sln
dotnet test tests\CmdDock.Tests\CmdDock.Tests.csproj
dotnet run --project src\CmdDock.App\CmdDock.App.csproj
```
Use your installed .NET executable path if not on PATH. `src/CmdDock.Core` command/store/execution, `src/CmdDock.Widget` widget COM/Card, `src/CmdDock.App` UI/MSIX, `tests` xUnit checks. [Privacy](PRIVACY_POLICY.md). Store packaging scripts and runFullTrust declaration require normal Partner Center approval, signing and user consent; no Store or Windows runtime acceptance verified. Historical README marked MIT; no root LICENSE in checkout, verify rights.
