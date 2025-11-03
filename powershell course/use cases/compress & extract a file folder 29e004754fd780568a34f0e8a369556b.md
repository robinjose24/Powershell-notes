# compress & extract a file/folder

COMPRESSING A FILE INTO .zip

```powershell
Compress-Archive -Path "C:\PS1\Test1.log" -DestinationPath "C:\PS1\TestLogs.zip"
```

COMPRESSING A FOLDER INTO .zip

```powershell
Compress-Archive -Path "C:\PS1\MyFiles" -DestinationPath "C:\PS1\MyFiles.zip"
```

=====================================

EXTRACTING A .zip FILE 

-force  —-add 

```powershell
Extract-Archive -Path "C:\PS1\Myfiles.zip" -DestinationPath "C:\PS1" -Force
```

EXTRACTING A  .zip FOLDER

```powershell
Extract-Archive -Path "C:\PS1\MyFiles" -DestinationPath "C:\PS1\MyFiles.zip"
```