### 1) try a simple use case like sending a ping from an external network to my device specified by the REDOCTOBER env:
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
### 2) same thing but try connecting on a specified port:
```
$ cat connectandgo 
#!cmd alpine bash
#!/bin/bash
telnet $REDOCTOBER $PORT <<HEREDOC
quit
HEREDOC
echo "no errors for connectandgo" && exit 0

$ cat connectandgo | ssh joebwan@alpha.cmd.io :create connectandgo
Creating command... done

$ ssh joebwan@alpha.cmd.io :env connectandgo set REDOCTOBER=www.google.com
Setting REDOCTOBER on connectandgo... done

$ ssh joebwan@alpha.cmd.io :env connectandgo set PORT=80
Setting PORT on connectandgo... done

$ ssh joebwan@alpha.cmd.io :env connectandgo
PORT:         80
REDOCTOBER:   www.google.com

$ ssh joebwan@alpha.cmd.io connectandgo 
no errors for connectandgo
```