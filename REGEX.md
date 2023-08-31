A **[regular expression](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_regular_expressions?view=powershell-7.3)** is a pattern used to match text. It can be made up of literal characters, operators, and other constructs.

<table>
<tr><td>Code</td><td>Explanation</td>
<tr>
<td>

```powershell
'Trevor' -match '^T\w*' 
```

</td>
<td>Perform a regular expression match against a string value. # Returns $true and populates $matches variable</td>
</tr>
<tr>
<td>

```powershell
$matches[0]
```

</td>
<td>Returns 'Trevor', based on the above match</td>
</tr>
<tr>
<td>

```powershell
@('Trevor', 'Billy', 'Bobby') -match '^B'
```

</td>
<td>Perform a regular expression match against an array of string values. Returns Billy, Bobby</td>
</tr>
<td>

```powershell
$regex = [regex]'(\w{3,8})'
$regex.Matches('Trevor Bobby Dillon Joe Jacob').Value
```

</td>
<td>Find multiple matches against a singleton string value.</td>
</tr>
</table>