# writing content operations

WRITE CONTENT INSIDE THE  txt.FILE

```powershell
//removes everything and adds these values
set-content -path "C:\PS1\Test.txt" -Value "Hello Rob" 

//keeps the content and adds more content
Add-Content -path "C:\PS1\Test.txt" -Value "Hello Jose"
```

WRITE CONTENT TO AN EXCEL FILE

create a blank excel file

$excel —store the xl application temporarily

ComObject—component object eg, word, pdf, excel

.visible=  true//happens in foreground

              =false//happens in background

```powershell
$excel =New-Object -ComObject Excel.Application
$excel.visible=$false

$workbook=$excel.Workbooks.Open("C:\PS1\Book1.xlsx")
$sheet=$workbook.sheets.item(1)
$sheet.cells.item(1,1).value="Robin"
$sheet.cells.item(2,1).value="jose"
$sheet.cells.item(3,1).value="simon"
$sheet.cells.item(4,1).value="gokul"

$workbook.save()
$workbook.close()
```