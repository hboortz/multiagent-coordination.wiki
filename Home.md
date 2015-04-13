Welcome to the multiagent-coordination wiki!

The labview project is saved as TankBotControlProject.lvproj  
The gui is saved in the "UDP Tank Drive Hindbrain.vi" file

The trackbot's low level system is handled in labview, and can communicate to a ROS environment by sending UDP packets. The IP address of the trackbot is fixed as 192.168.17.150 on the OLIN-ROBOTICS network.

In order to send a 
`test_udp.txt`:  
`100%100`

`nc -vu 192.168.17.150 7070 < test_udp.txt`

In order to receive data from the GPS
`nc -ulv 61557`

In order to connect via remote server from Ubuntu to the trackbot, download Remmina Remote Desktop Client. Connect to the trackbot computer by creating a new connection, inputting the IP address 192.168.17.150 and the username and password of the trackbot. In the advanced settings, change the security from "Negotiable" to "RDP". 