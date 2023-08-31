<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
Get-Process | Group-Object -Property Name
```
</td>
<td>Group objects by property name</td>
</tr>
<tr>
<td>

```powershell
Get-Process | Sort-Object -Property Id
```
</td>
<td>Sort objects by a given property name</td>
</tr>
<tr>
<td>

```powershell
Get-Process | Where-Object -FilterScript { $PSItem.Name -match '^c' }
```
</td>
<td>Filter objects based on a property matching a value</td>
</tr>
<tr>
<td>

```powershell
Get-Process | Where-Object Name -match '^c'
```
</td>
<td>Abbreviated form of the previous statement</td>
</tr>
</table>