# System administration

#Manage Services

Managing services ( Get-service, Start-Service, Stop-service )

service—anything that runs in the background without user interference

eg/ clock, software updates

process—runs bcoz of human interference, opening word,excel

```powershell
Get-Service -Name "wuauserv"
//tells whether the service is running or not
---------------------------------
//to stop the running service
Stops-Service -Name "wuauserv"

Get-Service -Name "wuauserv"
---------------------------------
//to start the service
Start-Service -Name "wuauserv"

Get-Service -Name "wuauserv"
---------------------------------

```

#MANAGE PROCESSES (Get-process, Start-process, Stop-process)

```powershell
Get-Process -Name "Notepad"

//to Stop the process
Stop-Process -Name "Notepad"

Get-Process -Name "Notepad"   //cant find
--------------------------------
//to start the process
Start-Process -FilePath "Notepad.exe"  //opens notepad
--------------------------------

```

#MANAGE EVENTLOGS

```powershell
Get-EventLog -List
----------------------------------
//to get the latest 20logs
Get-EventLog -LogName Application -Newest 20
------------------------------------
//to fetch the security logs, open vscode as "run as Adminstartor"
Get-EventLog -LogName Security -Newest 20
------------------------------------
Get-EventLog -LogName Application Source "Chrome" -Newest 20
--------------------------------------
Get-EventLog -LogName Application Source "MsiInstaller" -Newest 20 | Select-Object Timegenerated, Message

```

#WINDOWS MANAGEMENT INSTRUMENTATION (WMI )

gives detail about instruments

```powershell
Get-WmiObject -class Win32_processor
-----------------------------------
Get-WmiObject -class Win32_diskdrive
-----------------------------------
Get-WmiObject -class Win32_NetworkAdapter
-------------------------------------
Get-WmiObject -class Win32_PhysicalMemory
-------------------------------------
Get-WmiObject -class Win32_bios
-------------------------------------
 
```