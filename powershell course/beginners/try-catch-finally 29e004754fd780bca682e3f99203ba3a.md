# try-catch-finally

create a txt file with content HELLO WORLD

copy the path

```powershell
Get-Content -Path "C:\users\rakes\onedrive\desktop\file.txt"
Get-Content -Path "C:\dontknow.txt"
"hello...."
```

even if there is any error, powershell continues to execute rest of the commands

write **-ErrorAction Stop** to stop the execution of commands

```powershell
try{
  Get-Content -Path "C:\dontknow.txt" -ErrorAction Stop
}
catch{
  Write-Output("Error: $($_.Exception.Message)")
  Get-Content -Path "C:\users\rakes\onedrive\desktop\file.txt"
}
finally{
  Write-Output("File operations closed")
  }  

```

o/p

error:cannot find path "C:\dontknow.txt" **because** it doesnt exist

hello rakesh

hello world

File operations closed