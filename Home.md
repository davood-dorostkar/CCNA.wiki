## Connection
1. connect the switch to the computer

2. open a terminal over serial port (with putty)
## Initialization
```
enable
show startup-config
show running-config
```
## VLAN
check for available VLANs:
```
show vlan
```
Create a VLAN:
```
config
vlan database // enter vlan database mode
vlan <ID>
end
```
## Enter global configuration mode
```
configure t
```
## Set host name
```
hostname NameForSwitch
```
## Set IP
enter created VLAN in interface mode:
```
int vlan <CREATED ID>
```
assign static IP address to the switch:
```
ip address 192.168.71.3 255.255.255.0
```
to show the settings:
```
do show int vlan1
``` 
then you can ping the switch from outside
## Virtual terminal (SSH) setup
check for number of VTYs:
```
line vty 0 ?
```
set password for SSH:
```
line vty 0 15
password PASSWORD
login
exit
```
## Set password for other ports
```
line con 0 
password PASSWORD
login
exit
```
```
line aux 0
password PASSWORD
login
exit
```
## Security
set an encrypted password for enable mode:
```
enable secret PASSWORD
```
encrypt the rest of passwords:
```
run service password-encryption
```
then you can encrypt each password using method 5:
```
password PASSWORD 5 encrypted-secret
```