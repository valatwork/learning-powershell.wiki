## Command structure 
Verb-Noun 
(DoSomething-ToSomething) 

`Get-Verb`

Returns a list of approved verbs, in alphabetical list 

```powershell
Get-Verb -Verb R*
```

Returns a list of all the verbs starting with R

```powershell
Get-Command
```

Returns a list of all the commands available on the system


`Get-Command -Name 'commandname'`

```powershell
Get-Command -Name ping
```

Returns details regarding PING.EXE, as PS can be used to run CMD commands

```
CommandType     Name                                               Version    Source                                                                                                          
-----------     ----                                               -------    ------                                                                                                          
Application     PING.EXE                                           10.0.19... C:\WINDOWS\system32\PING.EXE
```     

### Aliases

```powershell
Get-Alias -Name cls
```

Returns the full command name

## Help System

`Get-Help`

```powershell
Get-Help -Name Get-Content -Parameter Tail
```
The following command will open the relevant help page
```powershell
Get-Help -Name Get-Content -Online
```

Help content can be displayed locally on the powershell terminal

To save the help content locally, run

`Update-Help`

```powershell
Get-Help -Name Get-Content -Detailed
```

```powershell
Get-Help -Name Get-Content -Full
```
