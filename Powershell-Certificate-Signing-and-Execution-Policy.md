# Powershell Digital Signing
This document outlines execution policies and how to digitally sign a .PS1 file to run on your pc.

## Execution Policy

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

## Changing an execution policy
You can change your execution policy by running a Set-ExecutionPolicy code.

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine`

## Signing a script