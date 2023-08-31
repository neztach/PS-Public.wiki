<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
Get-PSDrive
```
</td>
<td>List all the PSDrives on the system</td>
</tr>
<tr>
<td>

```powershell
New-PSDrive -Name videos -PSProvider Filesystem -Root x:\data\content\videos
```
</td>
<td>Create a new PSDrive that points to a filesystem location</td>
</tr>
<tr>
<td>

```powershell
New-PSDrive -Name h -PSProvider FileSystem -Root '\\storage\h$\data' -Persist
```
</td>
<td>Create a persistent mount on a drive letter, visible in Windows Explorer</td>
</tr>
<tr>
<td>

```powershell
Set-Location -Path videos:
```
</td>
<td>Switch into PSDrive context</td>
</tr>
<tr>
<td>

```powershell
Remove-PSDrive -Name xyz
```
</td>
<td>Delete a PSDrive</td>
</tr>
</table>