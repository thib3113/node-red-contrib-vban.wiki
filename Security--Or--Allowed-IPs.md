On this project, you will see multiple configuration like "allowed IPs" .

We can divide this usage in two categories : 
 - The server
 - nodes using the server

## Server configuration
The configuration of the server, will allow/block all IPs out of the scope, allowing to secure the project, by reading only "safe" buffer .
This configuration can be larger, and contain all of your local ips . Or if you want to protect you more, you can allow only IPs that will be allowed to talk with this server .

## Node configuration
The configuration of nodes, allow you to "select" the message, depending of the sender IP . 
So, you can reuse a server on multiples nodes, and selecting a specific sender for this node ! . 

Example : 
Server can allow full `192.168.0.0` ( `192.168.0.0/16` ), and a node can only wait for message from `192.168.1.3` , and another one can wait from `192.168.23.2`