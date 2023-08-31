<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
Get-Command -Module PowerShellGet
```
</td>
<td>Explore commands to manage PowerShell modules</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
Find-Module -Tag cloud
```
</td>
<td>Find modules in the PowerShell Gallery with a "cloud" tag</td>
</tr>
<tr>
<td>

```powershell
Find-Module -Name ps*
```
</td>
<td>Find modules in the PowerShell Gallery whose name starts with "PS"</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
Install-Module -Name NameIT -Scope CurrentUser -Force
```
</td>
<td>Install a module to your personal directory (non-admin)</td>
</tr>
<tr>
<td>

```powershell
Install-Module -Name NameIT -Force
```
</td>
<td>Install a module to your personal directory (admin / root)</td>
</tr>
<tr>
<td>

```powershell
Install-Module -Name NameIT -RequiredVersion 1.9.0
```
</td>
<td>Install a specific version of a module</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
Uninstall-Module -Name NameIT
```
</td>
<td>Uninstall module called "NameIT", only if it was installed via Install-Module</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
Register-PSRepository -Name <repo> -SourceLocation <uri>
```
</td>
<td>Configure a private PowerShell module registry</td>
</tr>
<tr>
<td>

```powershell
Unregister-PSRepository -Name <repo>
```
</td>
<td>Deregister a PowerShell Repository</td>
</tr>
</table>