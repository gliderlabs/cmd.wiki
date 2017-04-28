A simple vpn/firewall troubleshooting case: send a ping from an external network to my device:
```
$ cat onepingonly 
#!cmd alpine bash
#!/bin/bash
ping -c 1 $REDOCTOBER

$ cat onepingonly | ssh joebwan@alpha.cmd.io :create hunt:onepingonly
Creating command... done

$ ssh joebwan@alpha.cmd.io :env hunt:onepingonly set REDOCTOBER=www.google.com
Setting REDOCTOBER on hunt:onepingonly... done

$ ssh joebwan@alpha.cmd.io hunt:onepingonly 
PING www.google.com (172.217.3.36): 56 data bytes
64 bytes from 172.217.3.36: seq=0 ttl=47 time=1.648 ms

--- www.google.com ping statistics ---
1 packets transmitted, 1 packets received, 0% packet loss
round-trip min/avg/max = 1.648/1.648/1.648 ms
```
***
Try connecting on a specific port:
```
$ cat connectonport 
#!cmd alpine bash
#!/bin/bash
telnet $REDOCTOBER $PORT <<HEREDOC
quit
HEREDOC
echo "no errors for connectonport" && exit 0

$ cat connectandgo | ssh joebwan@alpha.cmd.io :create connectonport
Creating command... done

$ ssh joebwan@alpha.cmd.io :env connectonport set REDOCTOBER=www.google.com
Setting REDOCTOBER on connectonport... done

$ ssh joebwan@alpha.cmd.io :env connectonport set PORT=80
Setting PORT on connectonport... done

$ ssh joebwan@alpha.cmd.io :env connectonport
PORT:         80
REDOCTOBER:   www.google.com

$ ssh joebwan@alpha.cmd.io connectonport 
no errors for connectonport
```
***
How long can my script live?
```
$ cat sandsofthehourglass 
#!cmd alpine bash
#!/bin/bash
alive="1"
count="0"
while [ $alive -gt 0 ] 
do
 sleep 1;
 count=$[$count+1]
 echo "$count"
done

$ cat sandsofthehourglass | ssh joebwan@alpha.cmd.io :create sandsofthehourglass 
Creating command... done

CS0884:joebwan jberghof$ ssh joebwan@alpha.cmd.io sandsofthehourglass 
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
maximum runtime exceded
```