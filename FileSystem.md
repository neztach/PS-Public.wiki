<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
New-Item -Path c:\test -ItemType Directory
```
</td>
<td>Create a directory</td>
</tr>
<tr>
<td>

```powershell
mkdir -Path c:\test2
```
</td>
<td>Create a directory (short-hand)</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
New-Item -Path c:\test\myrecipes.txt
```
</td>
<td>Create an empty file</td>
</tr>
<tr>
<td>

```powershell
Set-Content -Path c:\test.txt -Value ''
```
</td>
<td>Create an empty file</td>
</tr>
<tr>
<td>

```powershell
[System.IO.File]::WriteAllText('testing.txt', '')
```
</td>
<td>Create an empty file using .NET Base Class Library</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
Remove-Item -Path testing.txt
```
</td>
<td>Delete a file</td>
</tr>
<tr>
<td>

```powershell
[System.IO.File]::Delete('testing.txt')
```
</td>
<td>Delete a file using .NET Base Class Library</td>
</tr>
</table>