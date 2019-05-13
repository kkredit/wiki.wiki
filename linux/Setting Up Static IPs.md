
# Configuring Static IP Addresses

## Purpose

It is easy to forget exactly how to setup static IP addresses. It can be hard to find information
like the gateway and nameservers for the your network. Searching the web for a solution each and
every time is annoying. This wiki page tries to store this information into one convenient location.

`<note>`This page assumes the interface you are configuring is called ''eth0''. Interfaces may have
many names. To see the interfaces on your device, run ''ifconfig''.`</note>`
---------------------------------- -----------------------------------------------------------------
![Info](../icons/images/info.png)\ This page assumes the interface you are configuring is called
                                   ''eth0''. Interfaces may have many names. To see the interfaces
                                   on your device, run ''ifconfig''.

------------------------------------------------------------

----
## Common

#### Basic Steps

 *  If using VirtualBox bridging, it can be helpful to ''sudo apt install bridge-utils''

#### Network Information You'll Need

For an example network:

 | Netmask     | Network     | Broadcast       | Gateway     | DNS servers | Search domains | 
 | -------     | -------     | ---------       | -------     | ----------- | -------------- | 
 | 255.255.0.0 | 192.168.0.0 | 192.168.255.255 | 192.168.0.1 | 92.168.0.1  | yournet.local  | 

----
## Platform Specific

### Configuring On Ubuntu

#### Network Manager method

This method is the simplest way to configure a static IP. If all you need is a static IP for your
desktop, this is a good method.

 1.  Right Click the **Network Connection** icon in the top left of the screen and select
       **Edit Connections**.
 2.  Select **Auto eth0** and click **Edit**.
 3.  Select the **IPv4 Settings** tab and enter the following information:

    * **Method** - Manual
    * Add a new entry in the **Address** list with the following:
      * Your address
      * Netmask
      * Gateway
    * DNS Servers
    * Search domains
 4.  Click **Apply**.
 5.  You may need to restart for the changes to take effect. ''sudo service networking restart''
       also sometimes works.

#### /etc/network/interfaces method

If you are using a lighter (perhaps headless) version of Ubuntu or need finer control of the
networking configuration, modifying the ''/etc/network/interfaces'' best solution.

A basic static IP configuration is shown here. Also shown is interface ''eth1'' configured to use
DHCP:

    auto lo
    iface lo inet loopback

    auto eth0
    iface eth0 inet static
      address YOUR_IP
      netmask NETMASK
      network NETWORK
      broadcast BROADCAST
      gateway GATEWAY
      dns-nameservers NAMESERVERS
      dns-search SEARCH_DOMAINS

    auto eth1
    iface eth1 inet dhcp


A static IP configuration using bridging is shown here:

    auto lo
    iface lo inet loopback

    auto eth0
    iface eth0 inet manual
      up ip link set eth0 up

    auto br0
    iface br0 inet static
      address YOUR_IP
      netmask NETMASK
      network NETWORK
      broadcast BROADCAST
      gateway GATEWAY
      dns-nameservers NAMESERVERS
      dns-search SEARCH_DOMAINS
      bridge_ports eth0


----

### Configuring On Ubuntu with Netplan

TODO

There is a reference [here](https///www.linuxjournal.com/content/have-plan-netplan)

