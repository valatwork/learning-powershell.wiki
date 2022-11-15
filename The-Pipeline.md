## The Pipeline

A pipeline is a series of commands connected by pipeline operators. Each pipeline operator sends the results of the preceding command to the next command.

Create a variable
```powershell
$service = Get-Service -DisplayName 'Windows Update'
````
and then pipe it

```powershell
$service | Get-Member
```

(**Get-Member allows to see all the methods and properties of every single object in PowerShell**)

```powershell
PS C:\lab\ps $service | Select-Object -Property *
```

```
Name                : wuauserv
RequiredServices    : {rpcss}
CanPauseAndContinue : False
CanShutdown         : False
CanStop             : True
DisplayName         : Windows Update
DependentServices   : {}
MachineName         : .
ServiceName         : wuauserv
ServicesDependedOn  : {rpcss}
ServiceHandle       : SafeServiceHandle
Status              : Running
ServiceType         : Win32OwnProcess, Win32ShareProcess
StartType           : Manual
Site                : 
Container           : 
```

The -PassThru parameter can be added to output the object the command is working with

```powershell
PS C:\lab\ps> Get-Service -DisplayName 'Windows Update' | Start-Service -PassThru
```
```
Status   Name               DisplayName                           
------   ----               -----------                           
Running  wuauserv           Windows Update         
```