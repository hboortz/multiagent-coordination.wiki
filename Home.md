Welcome to the multiagent-coordination wiki!

The trackbot's low level system is handled in labview, and can communicate to a ROS environment by sending UDP packets. The IP address of the trackbot is fixed as 192.168.17.150 on the OLIN-ROBOTICS network.

`test_udp.txt`
------------
`500%500`

`nc -vu 192.168.17.150 7070 < test_udp.txt`