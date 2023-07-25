```
Sudo apt install net-tools 
```
To enable ecal cloud: 
```
For Windows: C:\ProgramData\eCAL\ecal.ini
For Ubuntu:Sudo nano /etc/ecal/ecal.ini 
[network] 
	network_enabled           = true 
	multicast_ttl             = 2 
Sudo nmcli connection edit <network_name> 
```
Inside nmcli: 
```
Print ipv4 
Set ipv4.routes 239.0.0.0/24 0.0.0.0 1 (last input, 1, is the metric, lower means higher priority) 
Print connection 
Set connection-autoconnect-priority ${number} (number is metric higher means higher priority, this is optional) 
Set connection-autoconnect-retries 0 (0 tries to reconnect all the time while the default, -1, only tries 4 times before stopping, this is optional) 
Save persistent 
```
```
Sudo nmcli connection down <network_name> 
Sudo nmcli connection up <network_name> 
Route -n (make sure that the added route for ecal multicast is there) 
```