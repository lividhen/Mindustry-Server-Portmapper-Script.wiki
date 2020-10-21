The lines that open the port are 31 and 32. Anywhere in those lines after java -jar portmapper.jar, you can add your ip address. Do not split up other arguments. Example (line 31):
`start java -jar portmapper.jar -add -externalPort 6567 -internalPort 6567 `_>_`-ip 192.168.1.999`_<_` -description MindustryMultiplayer -protocol tcp` This would work.

 But if you were to do this: `start java -jar portmapper.jar -add `_>_`-externalPort -ip 192.168.1.999 6567`_<_` -internalPort 6567 -description MindustryMultiplayer -protocol tcp`That would not worke, because you are splitting up the -externalPort 6567 argument.


To add launch options to the server its self you are going to want to look here: https://mindustrygame.github.io/wiki/servers/#dedicated-servers
The line that launches the server is line 35. Please never remove the host launch option as it can make the port open before the server binds it, which can leave your network open to attacks.