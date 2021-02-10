# Powershell Digital Signing
In order to run personal PowerShell scripts, you need to be aware of the execution policy on your computer. PowerShell comes with 4 different execution policies.


| Setting | Description |
|---------|-------------|
|Unrestricted |No requirements; all scripts allowed |
|RemoteSigned |All local scripts allowed; only signed remote scripts |
|AllSigned    |All scripts need to be signed |
|Restricted |No scripts allowed |

You can get the PS execution policy on your PC by running:

`Get-ExecutionPolicy -List`

on a PS terminal.