<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
Get-Command
```
</td>
<td>Retrieves a list of all the commands available to PowerShell</td>
<tr><td colspan='2'>(native binaries in $env:PATH + cmdlets / functions from PowerShell modules)</td></tr>
<tr>
<td>

```powershell
Get-Command -Module Microsoft*
```
</td>
<td>Retrieves a list of all the PowerShell commands exported from modules named Microsoft*</td>
</tr>
<tr>
<td>

```powershell
Get-Command -Name *item
```
</td>
<td>Retrieves a list of all commands (native binaries + PowerShell commands) ending in "item"</td>
</tr>
<tr>
<td>

```powershell
Get-Help
```
</td>
<td>Get all help topics</td>
</tr>
<tr>
<td>

```powershell
Get-Help -Name about_Variables
```
</td>
<td>Get help for a specific about_* topic (aka. man page)</td>
</tr>
<tr>
<td>

```powershell
Get-Help -Name Get-Command
```
</td>
<td>Get help for a specific PowerShell function</td>
</tr>
<tr>
<td>

```powershell
Get-Help -Name Get-Command -Parameter Module
```
</td>
<td>Get help for a specific parameter on a specific command</td>
</tr>
</table>