<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
$Params = @{
    Uri = 'https://api.github.com/events'
    Method = 'Get'
}
Invoke-RestMethod @Params
```
</td>
<td>Call a REST API, using the HTTP GET method</td>
</tr>
</table>