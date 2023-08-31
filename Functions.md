<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
Function add ($a, $b) { $a + $b }
```
</td>
<td>A basic PowerShell function</td>
</tr>
<tr><td colspan="2"></td></tr>
<tr>
<td>

```powershell
Function Do-Something {
    [CmdletBinding()]
    Param ()
    Begin { }
    Process { }
    End { }
}
```
</td>
<td>A PowerShell Advanced Function, with all three blocks declared: BEGIN, PROCESS, END</td>
</tr>
</table>