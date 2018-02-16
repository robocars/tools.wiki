Raspberry connects to the WiFi network as any other station, and will get an IP address assigned by the network (DHCP). Unfortunately, this IP address is not predictable but you need to know it in order to connect through SSH.

Here are some way to go :
- Use the ip2slack.sh script which will send a chat message in Slack (https://git.renault-digital.com/Deep4L/tools/blob/master/ip2slack.sh)
- Use Mobile App like Fing which scans the network and help you to find the IP address assigned to your raspberry (please, change the default hostname of your raspberry to a unique one, it will appear in list of machine detected by Fing)
- Use Bluetooth connection to rpi (ssh over bluetooth)
- If you're a Mac owner, follow https://www.journaldulapin.com/2015/08/31/acceder-au-raspberry-pi-via-bonjour/
- Another alternative : start automatically a hotspot if no other wifi network is found : http://www.raspberryconnect.com/network/item/331-raspberry-pi-auto-wifi-hotspot-switch-direct-connection