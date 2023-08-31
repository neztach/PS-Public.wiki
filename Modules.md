<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
Get-Command -Name *module* -Module mic*core
```
</td>
<td>Which commands can I use to work with modules?</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
Get-Module -ListAvailable
```
</td>
<td>Show me all of the modules installed on my system (controlled by $env:PSModulePath)</td>
</tr>
<tr>
<td>

```powershell
Get-Module
```
</td>
<td>Show me all of the modules imported into the current session</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
$PSModuleAutoLoadingPreference = 0
```
</td>
<td>Disable auto-loading of installed PowerShell modules, when a command is invoked</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
Import-Module -Name NameIT
```
</td>
<td>Explicitly import a module, from the specified filesystem path or name (must be present in $env:PSModulePath)</td>
</tr>
<tr>
<td>

```powershell
Remove-Module -Name NameIT
```
</td>
<td>Remove a module from the scope of the current PowerShell session</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
New-ModuleManifest
```
</td>
<td>Helper function to create a new module manifest. You can create it by hand instead.</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
New-Module -Name trevor -ScriptBlock {
    Function Add($a,$b) { $a + $b }
}
```
</td>
<td>Create an in-memory PowerShell module (advanced users)</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
New-Module -Name trevor -ScriptBlock {
    Function Add($a,$b) { $a + $b }
} | Import-Module
```
</td>
<td>Create an in-memory PowerShell module, and make it visible to Get-Module (advanced users)</td>
</tr>
</table>