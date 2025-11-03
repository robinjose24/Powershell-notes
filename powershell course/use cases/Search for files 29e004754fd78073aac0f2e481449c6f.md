# Search for files

-Recurse —to go inside the subfolders and check

shows all txt files inside that folder

```powershell
Get-ChildItem -Path "C:\PS1" -Filter "*.txt" -Recurse

//if dont know the exact file name add* 
Get-ChildItem -Path "C:\PS1" -Filter "book*.xlsx" -Recurse

```