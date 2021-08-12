# BeagleBone black basics

For now, this is the way to login: `ssh root@192.168.7.2`.
There should be no password.


# Network setup

## On host:

    echo 1 | sudo tee /proc/sys/net/ipv4/ip_forward
    sudo iptables --table nat --append POSTROUTING --out-interface <local_internet_intf> -j MASQUERADE
    sudo iptables --append FORWARD --in-interface <bb_usb_interface> -j ACCEPT
    # This next command is not always needed(?)
    sudo iptables --append FORWARD -m state --state RELATED,ESTABLISHED -j ACCEPT

## On BBB:

    route add default gw 192.168.7.1



https://opencoursehub.cs.sfu.ca/bfraser/grav-cms/cmpt433/guides/files/Networking.pdf
