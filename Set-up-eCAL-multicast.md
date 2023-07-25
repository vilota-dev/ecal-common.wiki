```
Sudo apt install net-tools 
```
Device with GUI can follow https://eclipse-ecal.github.io/ecal/getting_started/cloud.html#getting-started-cloud else CLI can follow the following

To enable ecal cloud: 
```
For Windows is in C:\ProgramData\eCAL\ecal.ini
For Ubuntu: Sudo nano /etc/ecal/ecal.ini 
[network] 
	network_enabled           = true 
	multicast_ttl             = 2 
```
```
nmcli device show 
Sudo nmcli connection edit <GENERAL.CONNECTION> 
```
Inside nmcli: 
```
print ipv4 
set ipv4.routes 239.0.0.0/24 0.0.0.0 1 
save persistent 
quit
```
(last input, 1, is the metric, lower means higher priority) 

```
print connection 
set connection-autoconnect-priority ${number} (number is metric higher means higher priority, this is optional) 
set connection-autoconnect-retries 0 (0 tries to reconnect all the time while the default, -1, only tries 4 times before stopping, this is optional) 
save persistent 
```
```
Sudo nmcli connection down <network_name> 
Sudo nmcli connection up <network_name> 
Route -n (make sure that the added route for ecal multicast is there) 
```