# Shells

## Command Prompt

|   Application    |                                         Executable                                         |                                                               Shortcuts                                                                |                                                                                                                                                   Install                                                                                                                                                    |
| :--------------: | :----------------------------------------------------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|  Command Prompt  |                                C:\Windows\System32\cmd.exe                                 | Run: **cmd**<br />_(Hold Ctrl+Shift to Run as Admin)_<br />or<br />Win+X, A<br />_(Depending on Windows default terminal application)_ | Built in to Windows<br />_(If cmd.exe is missing or corrupt, run "SFC /ScanNow" in an elevated PowerShell to repair it, if that fails copy cmd.exe from a working device running the same Windows version or download an appropriate cmd.exe from [exefiles.com](https://www.exefiles.com/en/exe/cmd-exe/))_ |
| Windows Terminal | shell:AppsFolder\Terminal<br />_("C:\Program Files\WindowsApps" is a protected directory)_ | Run: **wt**<br />_(Hold Ctrl+Shift to Run as Admin)_<br />or<br />Win+X, A<br />_(Depending on Windows default terminal application)_  |                              `winget install Microsoft.WindowsTerminal`<br />or<br />`choco install microsoft-windows-terminal`<br />or<br />`scoop bucket add extras<br />scoop install extras/windows-terminal`<br />or<br />`ms-windows-store://pdp/?ProductId=9N0DX20HK701`                              |

## PowerShell

PowerShell
Windows Terminal

# CLI Applications

```dos
scoop bucket add extras
scoop install extras/windows-terminal
```
