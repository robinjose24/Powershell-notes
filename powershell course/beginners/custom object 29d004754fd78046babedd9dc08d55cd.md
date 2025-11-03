# custom object

syntax similar to hashtable.

in custom obj we can define as many properties, accessed by obj.property

```powershell
HASHTABLE
$settings= @{
    "AppName"="App1"
    "version"="1.2.3"
    "maxusers"=100
    }
    
$settings["version"]
-------------------------------------
create CUSTOM OBJECT 
SYNTAX
$person=[PSCustomObject]@{
    Name=value
    }
    
$person=[PSCustomObject]@{
    FirstName="John"
    LastName="paul"
    age=41
 }
 $person.FirstName         //John
 "Full Name: $($person.FirstName) $($person.LastName)"
 ------------------------------------
   LIST OF CUSTOM OBJECTS
   
   $employees =@(
      [PSCustomObject] @ {Name="Alice" ;Age=41 ; Role= "Manager"}
      [PSCustomObject] @ {Name="John" ;Age=56 ; Role= "Developer"}
      [PSCustomObject] @ {Name="Bob" ;Age=39 ; Role= "Tester"}
   )  
   
   ITERATING THROUGH LIST OF CUSTOM OBJECTS
   
   foreach($i in $employees)
   {
     $i.Name
   }   
    
   Alice
   John
   Bob
    
   foreach($i in $employees)
   {
     "$($i.Name), $($i.Age), $($i.Role)"
   }  
   
   Alice,41,Manager
   John,56,Developer
   Bob,39,Tester
```

LIST OF CUSTOM OBJECTS

—make it in one line use ;