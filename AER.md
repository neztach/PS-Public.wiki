<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
$Watcher = [System.IO.FileSystemWatcher]::new('c:\tmp')
Register-ObjectEvent -InputObject $Watcher -EventName Created -Action {
    Write-Host -Object 'New file created!!!'
}
```
</td>
<td>Register for filesystem events</td>
</tr>
<tr>
<td>

```powershell
$Timer = [System.Timers.Timer]::new(5000)
Register-ObjectEvent -InputObject $Timer -EventName Elapsed -Action {
    Write-Host -ForegroundColor Blue -Object 'Timer elapsed! Doing some work.'
}
$Timer.Start()
```
</td>
<td>Perform a task on a timer (ie. every 5000 milliseconds)</td>
</tr>
</table>