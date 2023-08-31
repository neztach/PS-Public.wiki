**[Operators](https://www.codecademy.com/resources/docs/powershell/operators)** are used to perform specific mathematical or logical functions on data, often stored in variables. PowerShell offers multiple types of operators to manipulate data including:

* Arithmetic Operators
* Assignment Operators
* Unary Operators
* Equality Comparison Operators
* Logical Operators


<table>
<tr><td>Code</td><td>Explanation</td>
<tr>
<td>

```powershell
$a = 2
```
</td>
<td>Basic variable assignment operator</td>
</tr>
<tr>
<td>

```powershell
$a += 1
```
</td>
<td>Incremental assignment operator</td>
</tr>
<tr>
<td>

```powershell
$a -= 1
```
</td>
<td>Decrement assignment operator</td>
</tr>
<tr>
<td>

```powershell
$a -eq 0
```
</td>
<td>Equality comparison operator</td>
</tr>
<tr>
<td>

```powershell
$a -ne 5
```
</td>
<td>Not-equal comparison operator</td>
</tr>
<tr>
<td>

```powershell
$a -gt 2
```
</td>
<td>Greater than comparison operator</td>
</tr>
<tr>
<td>

```powershell
$a -lt 3
```
</td>
<td>Less than comparison operator</td>
</tr>
<tr>
<td>

```powershell
$FirstName = 'Trevor'
$FirstName -like 'T*'
```
</td>
<td>Perform string comparison using the -like operator, which supports the wildcard (*) character. Returns $true</td>
</tr>
<tr>
<td>

```powershell
$BaconIsYummy = $true
$FoodToEat = $BaconIsYummy ? 'bacon' : 'beets'
```
</td>
<td>Sets the $FoodToEat variable to 'bacon' using the ternary operator</td>
</tr>
<tr>
<td>

```powershell
'Celery' -in @('Bacon', 'Sausage', 'Steak', 'Chicken')
```
</td>
<td>Returns boolean value indicating if left-hand operand exists in right-hand array</td>
</tr>
<tr>
<td>

```powershell
'Celery' -notin @('Bacon', 'Sausage', 'Steak')
```
</td>
<td>Returns $true, because Celery is not part of the right-hand list</td>
</tr>
<tr>
<td>

```powershell
5 -is [string]
```
</td>
<td>Is the number 5 a string value? No. Returns $false.</td>
</tr>
<tr>
<td>

```powershell
5 -is [int32]
```
</td>
<td>Is the number 5 a 32-bit integer? Yes. Returns $true.</td>
</tr>
<tr>
<td>

```powershell
5 -is [int64]
```
</td>
<td>Is the number 5 a 64-bit integer? No. Returns $false.</td>
</tr>
<tr>
<td>

```powershell
'Trevor' -is [int64]
```
</td>
<td>Is 'Trevor' a 64-bit integer? No. Returns $false.</td>
</tr>
<tr>
<td>

```powershell
'Trevor' -isnot [string]
```
</td>
<td>Is 'Trevor' NOT a string? No. Returns $false.</td>
</tr>
<tr>
<td>

```powershell
'Trevor' -is [string]
```
</td>
<td>Is 'Trevor' a string? Yes. Returns $true.</td>
</tr>
<tr>
<td>

```powershell
$true -is [bool]
```
</td>
<td>Is $true a boolean value? Yes. Returns $true.</td>
</tr>
<tr>
<td>

```powershell
$false -is [bool]
```
</td>
<td>Is $false a boolean value? Yes. Returns $true.</td>
</tr>
<tr>
<td>

```powershell
5 -is [bool]
```
</td>
<td>Is the number 5 a boolean value? No. Returns $false.</td>
</tr>
</table>
