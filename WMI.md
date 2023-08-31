<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
Get-CimInstance -ClassName Win32_BIOS
```
</td>
<td>Retrieve BIOS information</td>
</tr>
<tr>
<td>

```powershell
Get-CimInstance -ClassName Win32_DiskDrive
```
</td>
<td>Retrieve information about locally connected physical disk devices</td>
</tr>
<tr>
<td>

```powershell
Get-CimInstance -ClassName Win32_PhysicalMemory
```
</td>
<td>Retrieve information about install physical memory (RAM)</td>
</tr>
<tr>
<td>

```powershell
Get-CimInstance -ClassName Win32_NetworkAdapter
```
</td>
<td>Retrieve information about installed network adapters (physical + virtual)</td>
</tr>
<tr>
<td>

```powershell
Get-CimInstance -ClassName Win32_VideoController
```
</td>
<td>Retrieve information about installed graphics / video card (GPU)</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
Get-CimClass -Namespace root\cimv2
```
</td>
<td>Explore the various WMI classes available in the root\cimv2 namespace</td>
</tr>
<tr>
<td>

```powershell
Get-CimInstance -Namespace root -ClassName __NAMESPACE
```
</td>
<td>Explore the child WMI namespaces underneath the root\cimv2 namespace</td>
</tr>
</table>