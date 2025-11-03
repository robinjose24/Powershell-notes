# Folder/File operations

CREATE FOLDER

directory means folder here

allows only one time—folders with same name not allowed

```powershell
New-Item -Path "C:\PS1" -ItemType Directory
```

REMOVE FOLDER    (use CAREFULLY)

-Recurse  —-sometimes folder have many subfolders ,to delete it from the base subfolder to the top folder

-Force—-forcefully deleting (some files have readonly)

-Confirm—asks confirmation

```powershell
Remove-Item -Path "C:\PS1" -Recurse -Force -Confirm
```

CREATE SUBFOLDER

```powershell
New-Item -Path "C:\PS1\Sub1\Sub1_1" -ItemType Directory
```

CREATE FILE INSIDE A FOLDER

write filename with .extension

```powershell
New-Item -Path "C:\PS1\Test1.txt" -ItemType File
New-Item -Path "C:\PS1\Test1.csv" -ItemType File
New-Item -Path "C:\PS1\Test1.xlsx" -ItemType File
New-Item -Path "C:\PS1\Test1.log" -ItemType File
```