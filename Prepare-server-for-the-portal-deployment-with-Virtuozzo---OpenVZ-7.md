0. Make sure centos-8-x86_64 OS template is deployed:

```
# vzpkg list -O | grep centos-8-x86_64
centos-8-x86_64                    2020-12-30 12:56:56
```

1. Create a container:

```
# prlctl create simple-learning-portal --vmtype ct --ostemplate centos-8-x86_64
```

2. Configure the container (replace X.X.X.X with your IP):

```
# prlctl set simple-learning-portal --hostname learn --memsize 2G --swappages 2G --diskspace 40G --cpus 2 --nameserver 8.8.8.8,8.8.4.4 --onboot yes --offline-management off --ipadd X.X.X.X
```

3. Start the container and check that network does work:

```
# prlctl start cloudblue-learning-portal
# prlctl enter cloudblue-learning-portal
# su -
# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=118 time=3.05 ms
```

4. Add port forwarding (replace X.X.X.X with container's IP and XX with required port):

```
# firewall-cmd --permanent --zone=public --add-forward-port=port=1111:proto=tcp:toport=80:toaddr=172.16.15.11
# firewall-cmd --reload
```