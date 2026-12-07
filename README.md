# PowerShell for Beginners (8 short lessons)

Each lesson: read, run the examples, do the exercise. Open PowerShell (Win key, type `powershell`).

## 1. Cmdlets and Help
PowerShell commands are `Verb-Noun`.
```powershell
Get-Command -Verb Get | Select-Object -First 10
Get-Help Get-ChildItem -Examples
Get-Date
```
**Exercise:** find the cmdlet that lists running processes (hint: `Get-Command *process*`).

## 2. Files and Folders
```powershell
Get-Location                       # where am I (alias: pwd)
Get-ChildItem                      # list (alias: ls, dir)
Set-Location $HOME\Documents       # cd
New-Item -ItemType Directory demo
Get-Content file.txt               # cat
```
**Exercise:** make a folder `demo`, create a file in it with `Set-Content`, read it back.

## 3. The Pipeline (objects, not text)
```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 5 Name, CPU
Get-ChildItem | Where-Object Length -gt 1MB
Get-Process | Get-Member           # see what properties exist
```
**Exercise:** list the 5 largest files in your Downloads folder.

## 4. Variables and Types
```powershell
$name = "Ada"; $n = 42; $list = 1,2,3
"Hello $name, n+1 = $($n + 1)"
$list.Count
$h = @{ a = 1; b = 2 }; $h.a
```
**Exercise:** put `Get-Date` in a variable and print just the year.

## 5. Loops and Conditions
```powershell
foreach ($i in 1..3) { "item $i" }
Get-ChildItem | ForEach-Object { $_.Name.ToUpper() }
if (Test-Path C:\Windows) { "exists" } else { "missing" }
```
**Exercise:** print "even" or "odd" for numbers 1 to 10.

## 6. Functions and Scripts
```powershell
function Get-Square { param([int]$X) $X * $X }
Get-Square 7
```
Save as `hello.ps1`, run with `.\hello.ps1`. If blocked:
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
**Exercise:** write a function that returns the file count of a folder.

## 7. Errors and Safety
```powershell
Remove-Item .\demo -Recurse -WhatIf   # preview, deletes nothing
try { Get-Item C:\nope -ErrorAction Stop } catch { "caught: $($_.Exception.Message)" }
```
**Exercise:** always run a destructive command with `-WhatIf` first.

## 8. Real-World Tasks
```powershell
Get-ChildItem -Recurse -Filter *.log | Remove-Item -WhatIf
Import-Csv data.csv | Export-Csv out.csv -NoTypeInformation
Invoke-RestMethod https://api.github.com/zen
```
**Capstone:** write a script that renames all `.txt` files in a folder to add today's date prefix.

---
## Wrap-up
All 8 lessons were worked through with proof in [PROGRESS.md](PROGRESS.md). Open items: run a saved .ps1 script (needs the CurrentUser execution policy change) and the CSV and web API exercises from lesson 8.
Next steps: write your own scripts in a scripts/ folder, and read about_* help topics (Get-Help about_*).
