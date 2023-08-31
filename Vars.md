<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
$a = 0
```
</td>
<td>Initialize a variable</td>
</tr>
<tr>
<td>

```powershell
[int] $a = 'Trevor'
```
</td>
<td>Initialize a variable, with the specified type (throws an exception)</td>
</tr>
<tr>
<td>

```powershell
[string] $a = 'Trevor'
```
</td>
<td>Initialize a variable, with the specified type (doesn't throw an exception)</td>
</tr>
<tr><td colspan="2"></td></tr>
<tr>
<td>

```powershell
Get-Command -Name *varia*
```
</td>
<td>Get a list of commands related to variable management</td>
</tr>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
Get-Variable
```
</td>
<td>Get an array of objects, representing the variables in the current and parent scopes</td>
</tr>
<tr>
<td>

```powershell
Get-Variable | ? { $PSItem.Options -contains 'constant' }
```
</td>
<td>Get variables with the "Constant" option set</td>
</tr>
<tr>
<td>

```powershell
Get-Variable | ? { $PSItem.Options -contains 'readonly' }
```
</td>
<td>Get variables with the "ReadOnly" option set</td>
</tr>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
New-Variable -Name FirstName -Value Trevor
```
</td>
<td></td>
</tr>
<tr>
<td>

```powershell
New-Variable FirstName -Value Trevor -Option Constant
```
</td>
<td>Create a constant variable, that can only be removed by restarting PowerShell</td>
</tr>
<tr>
<td>

```powershell
New-Variable FirstName -Value Trevor -Option ReadOnly
```
</td>
<td>Create a variable that can only be removed by specifying the -Force parameter on Remove-Variable</td>
</tr>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
Remove-Variable -Name FirstName
```
</td>
<td>Remove a variable, with the specified name</td>
</tr>
<tr>
<td>

```powershell
Remove-Variable -Name FirstName -Force
```
</td>
<td>Remove a variable, with the specified name, that has the "ReadOnly" option set</td>
</tr>
</table>