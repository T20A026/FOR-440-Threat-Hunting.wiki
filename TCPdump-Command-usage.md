# TCP Dump

## Command Usage

Configure your interface of choice to promiscuous mode for use with TCP dump with the following command:

```sudo ifconfig ensXX promisc``` 

After that you can use the standard command ```tcpdump``` to start collecting data by default on all interfaces

Specifying an interface can be down with ```-i ensXX``` 

