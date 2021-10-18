Install Entware

Tweak /etc/profile  # PATH, aliases

```




Tweak /opt/init.d/S06tailscaled

```   
   #!/bin/sh
   
   ENABLED=yes
   PROCS=tailscaled
   ARGS="--state=/opt/var/tailscaled.state"
   PREARGS=""
   DESC=$PROCS
   PATH=/opt/sbin:/opt/bin:/opt/usr/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/>
   
   modprobe tun
   sleep 2
   
   . /opt/etc/init.d/rc.func
   
   echo 1 > /proc/sys/net/ipv4/ip_forward
   echo 1 > /proc/sys/net/ipv6/conf/all/forwarding 
   tailscale up --advertise-routes 192.168.11.0/24
   
```





check FreshTomato setup/startup with subnet routing

