`Use cases to try/eval so far:
* troubleshooting a tiny/minimal docker image

`# add something`

* simple utils/scripts that don't belong in the image

`# add something`

* health checks?

`$ cat onepingonly`
`#!cmd alpine bash`
`#!/bin/bash`
`ping -c 1 $REDOCTOBER`
`$ cat onepingonly | ssh joebwan@alpha.cmd.io :create hunt:onepingonly`
`Creating command... done`
`$ ssh joebwan@alpha.cmd.io :env hunt:onepingonly set REDOCTOBER=www.google.com`
`Setting REDOCTOBER on hunt:onepingonly... done`
`$ ssh joebwan@alpha.cmd.io hunt:onepingonly `
`PING www.google.com (172.217.3.36): 56 data bytes`
`64 bytes from 172.217.3.36: seq=0 ttl=47 time=1.648 ms`
` `
`--- www.google.com ping statistics ---`
`1 packets transmitted, 1 packets received, 0% packet loss`
`round-trip min/avg/max = 1.648/1.648/1.648 ms`

* hmmm...