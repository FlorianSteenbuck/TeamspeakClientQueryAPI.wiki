## Description
```php
teamspeak_socket_send($socket,$command)
```
This function use the pre initalized socket ([teamspeak_socket_init](https://github.com/BluscreamFanBoy/TeamspeakClientQueryAPI/wiki/teamspeak_socket_init)) to send some command to the client query.

## Parameters
`socket`<br>
The Client Query Socket must be a raw tcp socket connection. I recommend to use the [teamspeak_socket_init](https://github.com/BluscreamFanBoy/TeamspeakClientQueryAPI/wiki/teamspeak_socket_init) function, because you maybe get trouble with getting data from the response stream.

`command`<br>
The Command must be a String without "\n". I recommend to use the [tool.php](https://github.com/BluscreamFanBoy/TeamspeakClientQueryAPI/blob/master/tool.php) to find out more about the commands.

## Return Values
This Function return the next line of the response after sending the command.

## Examples

```php
//Create a connection to the current client query
$ts3query = teamspeak_socket_init();

//Send the Command to Change the nickname to "IamStupid"
echo teamspeak_socket_send($ts3query,"clientupdate client_nickname=IamStupid");
```

## Changelog

No Changes