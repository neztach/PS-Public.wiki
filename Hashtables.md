<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
$Person = @{
    FirstName = 'Trevor'
    LastName = 'Sullivan'
    Likes = @(
        'Bacon',
        'Beer',
        'Software'
    )
}
```
</td>
<td>Create a PowerShell HashTable</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
$Person.FirstName
```
</td>
<td>Retrieve an item from a HashTable</td>
</tr>
<tr>
<td>

```powershell
$Person.Likes[-1]
```
</td>
<td>Returns the last item in the "Likes" array, in the $Person HashTable (software)</td>
</tr>
<tr>
<td>

```powershell
$Person.Age = 50
```
</td>
<td>Add a new property to a HashTable</td>
</tr>
</table>