
<table>
<tr><td>Code></td><td>Explanation</td>
<tr>
<td>

```powershell
If (1 -eq 1) { }
```
</td>
<td>Do something if 1 is equal to 1</td>
</tr>
<tr>
<td>

```powershell
Do { 'hi' } While ($false)
```
</td>
<td>Loop while a condition is true (always executes at least once)</td>
</tr>
<tr>
<td>

```powershell
While ($false) { 'hi' }
```
</td>
<td>While loops are not guaranteed to run at least once</td>
</tr>
<tr>
<td>

```powershell
While ($true) { }
```
</td>
<td>Do something indefinitely</td>
</tr>
<tr>
<td>

```powershell
While ($true) { if (1 -eq 1) { break } }
```
</td>
<td>Break out of an infinite while loop conditionally</td>
</tr>
<tr>
<td>

```powershell
For ($i = 0; $i -le 10; $i++) { Write-Host $i }
```
</td>
<td>Iterate using a for..loop</td>
</tr>
<tr>
<td>

```powershell
ForEach ($item in (Get-Process)) { }
```
</td>
<td>Iterate over items in an array</td>
</tr>
<tr>
<td>

```powershell
Switch ('test') { 'test' { 'matched'; break } }
```
</td>
<td>Use the switch statement to perform actions based on conditions. Returns string 'matched'</td>
</tr>
<tr>
<td>

```powershell
Switch -Regex (@('Trevor', 'Daniel', 'Bobby')) {
    'o' { $PSItem; break }
}
```
</td>
<td>Use the switch statement with regular expressions to match inputs<br />NOTE: $PSItem or $_ refers to the "current" item being matched in the array</td>
</tr>
<tr>
<td>

```powershell
Switch -Regex (@('Trevor', 'Daniel', 'Bobby')) {
    'e' { $PSItem }
    'r' { $PSItem }
}
```
</td>
<td>Switch statement omitting the break statement. Inputs can be matched multiple times, in this scenario.</td>
</tr>
</table>