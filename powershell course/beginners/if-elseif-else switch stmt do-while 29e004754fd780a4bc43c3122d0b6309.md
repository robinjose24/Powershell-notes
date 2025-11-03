# if-elseif-else | switch stmt| do-while

```powershell
$age=25
if($age -le 18){
   Write-Output("you are minor")
   }
elseif($age -gt 18 -and $age -le 60){
   Write-Output("you are an adult")
   }
else{
   Write-Output("you are senior citizen")
   }      
```

SWITCH STMT

```powershell
$input="yellow"
switch($input){
   "red"{Write-Output "stop"}
   "yellow"{Write-Output "get ready"}   
   "green"{Write-Output "go"} 
   Default(Write-Output "unknown color"}  
```

DO-WHILE

—loop that executes a block of code atleast once, then continue executing the block until condition is true

```powershell
$count =0;
do{
  Write-Output $count
  $count++
}
while($count -le 5)

//0 1 2 3 4 5
```