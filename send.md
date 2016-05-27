## ```<send>``` element
An [[async-command]] can contain multiple ```<send>``` elements which define a string to send to the standard input of the remote server. In contrast to [[send-when]] elements, the ```<send>``` element sends the string immediately without waiting for any data to be received from the server.

The inner text of the element contains the value to send. Value declarations are supported for some operation types. See [[value declarations|value declaration]] for details.
### Example
```xml
<send>{dn:$1}</send>
```