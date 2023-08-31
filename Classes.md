<table>
<tr><td>Code</td><td>Explanation</td></tr>
<tr>
<td>

```powershell
class Person {
```
</td><td></td></tr>
<tr>
<td>

```powershell
    [string] $FirstName
```
</td>
<td>Define a class property as a string</td>
</tr>
<tr>
<td>

```powershell
    [string] $LastName = 'Sullivan'
```
</td>
<td>Define a class property with a default value</td>
</tr>
<tr>
<td>

```powershell
    [int] $Age
```
</td>
<td>Define a class property as an integer</td>
</tr>
<tr>
<td>

```powershell
  
    Person() {
```
</td>
<td>Add a default constructor (no input parameters) for a class</td>
</tr>
<tr>
<td>

```powershell
    }
```
</td><td></td></tr>
<tr>
<td>

```powershell
  
    Person([string] $FirstName) {
```
</td>
<td>Define a class constructor with a single string parameter</td>
</tr>
<tr>
<td>

```powershell
        $this.FirstName = $FirstName
    }
```
</td><td></td></tr>
<tr>
<td>

```powershell
  
    [string] FullName() {
        return '{0} {1}' -f $this.FirstName, $this.LastName
    }
}
```
</td><td></td></tr>
<tr>
<td>

```powershell
class Person {
    [string] $FirstName
    [string] $LastName = 'Sullivan'
    [int] $Age

    Person() {
    }

    Person([string] $FirstName) {
        $this.FirstName = $FirstName
    }

    [string] FullName() {
        return '{0} {1}' -f $this.FirstName, $this.LastName
    }
}
```
</td>
<td>Full Class</td>
</tr>
<tr>
<td>

```powershell
$Person01 = [Person]::new()
```
</td>
<td>Instantiate a new Person object.</td>
</tr>
<tr>
<td>

```powershell
$Person01.FirstName = 'Trevor'
```
</td>
<td>Set the FirstName property on the Person object.</td>
</tr>
<tr>
<td>

```powershell
$Person01.FullName()
```
</td>
<td>Call the FullName() method on the Person object. Returns 'Trevor Sullivan'</td>
</tr>
<tr><td colspan="2"> </td></tr>
<tr>
<td>

```powershell
class Server {
```
</td>
<td>Define a "Server" class, to manage remote servers. Customize this based on your needs.</td>
</tr>
<tr>
<td>

```powershell
    [string] $Name
```
</td><td></td></tr>
<tr>
<td>

```powershell
    [System.Net.IPAddress] $IPAddress
```
</td>
<td>Define a class property as an IPaddress object</td>
</tr>
<tr>
<td>

```powershell
    [string] $SSHKey = "$HOME/.ssh/id_rsa"
```
</td>
<td>Set the path to the private key used to authenticate to the server</td>
</tr>
<tr>
<td>

```powershell
    [string] $Username
```
</td>
<td>Set the username to login to the remote server with</td>
</tr>
<tr>
<td>

```powershell
  
    RunCommand([string] $Command) {
```
</td>
<td>Define a method to call a command on the remote server, via SSH</td>
</tr>
<tr>
<td>

```powershell
        ssh -i $this.SSHKey $this.Username@$this.Name $this.Command
    }
}
```
</td>
<td></td>
</tr>
<tr>
<td>

```powershell
class Server {
    [string] $Name
    [System.Net.IPAddress] $IPAddress
    [string] $SSHKey = "$HOME/.ssh/id_rsa"
    [string] $Username
  
    RunCommand([string] $Command) {
        ssh -i $this.SSHKey $this.Username@$this.Name $this.Command
    }
}
```
</td>
<td>Full class</td>
</tr>
<tr><td colspan="2"</td></tr>
<tr>
<td>

```powershell
$Server01 = [Server]::new()
```
</td>
<td>Instantiate the Server class as a new object</td>
</tr>
<tr>
<td>

```powershell
$Server01.Name = 'webserver01.local'
```
</td>
<td>Set the "name" of the remote server</td>
</tr>
<tr>
<td>

```powershell
$Server01.Username = 'root'
```
</td>
<td>Set the username property of the "Server" object</td>
</tr>
<tr>
<td>

```powershell
$Server01.RunCommand("hostname")
```
</td>
<td>Run a command on the remote server</td>
</tr>
</table>