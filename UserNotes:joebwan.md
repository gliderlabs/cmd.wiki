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

$ cat connectonport | ssh joebwan@alpha.cmd.io :create connectonport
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
count="0"
while [ "1" -gt 0 ] 
do
 sleep 1;
 count=$[$count+1]
 echo -n "$count "
done

$ cat sandsofthehourglass | ssh joebwan@alpha.cmd.io :create sandsofthehourglass 
Creating command... done

$ ssh joebwan@alpha.cmd.io sandsofthehourglass 
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27
 28 29 maximum runtime exceded
```
***
How can I set a description for my Command on :create requests?  After a quick review of the source it seems to be a minor patch:
```
$ git diff
diff --git a/app/builtin/create.go b/app/builtin/create.go
index 52f5780..7b3bbe2 100644
--- a/app/builtin/create.go
+++ b/app/builtin/create.go
@@ -48,6 +48,7 @@ var createCmd = func(sess cli.Session) *cobra.Command {
                                Name:   args[0],
                                User:   sess.User(),
                                Source: string(source),
+                               Description: args[1],
                        }
 
                        if err := cmd.Build(); err != nil {
```
***
How can I test this?  I'm new to 'go' but they're all the same right?
```
$ make
GOOS=darwin GOARCH=amd64 \
    go build -ldflags "-X main.Version=bd60d409e4bd33c6a4c60011bdb08764b9b18cab" -o build/darwin_amd64/cmd ./cmd/cmd
cmd/cmd/modules.go:4:2: cannot find package "github.com/gliderlabs/cmd/app/builtin" in any of:
	/usr/local/go/src/github.com/gliderlabs/cmd/app/builtin (from $GOROOT)
	~/go/src/github.com/gliderlabs/cmd/app/builtin (from $GOPATH)
.
.
.
cmd/cmd/cmd.go:6:2: cannot find package "github.com/mitchellh/panicwrap" in any of:
	/usr/local/go/src/github.com/mitchellh/panicwrap (from $GOROOT)
	~/go/src/github.com/mitchellh/panicwrap (from $GOPATH)

```
... hmmm ...
```
$ echo $GOPATH

$ echo $GOROOT

```
After catching up on slack #cmd:
```
$ make comlab dev
make: *** No rule to make target `comlab'.  Stop.
$ view Makefile # and notice I actually want 'dev'
$ make dev
comlab dev
make: comlab: No such file or directory
make: *** [dev] Error 1
```
Search engines are our friends: https://github.com/gliderlabs/comlab
```
$ git clone https://github.com/gliderlabs/comlab.git
Cloning into 'comlab'...
remote: Counting objects: 189, done.
remote: Total 189 (delta 0), reused 0 (delta 0), pack-reused 189
Receiving objects: 100% (189/189), 44.67 KiB | 0 bytes/s, done.
Resolving deltas: 100% (46/46), done.

$ cd comlab && make install
glide install
make: glide: No such file or directory
make: *** [install] Error 1

```
Is this glide? https://github.com/Masterminds/glide.git
```
$ git clone https://github.com/Masterminds/glide.git
Cloning into 'glide'...
remote: Counting objects: 6255, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 6255 (delta 1), reused 0 (delta 0), pack-reused 6253
Receiving objects: 100% (6255/6255), 2.12 MiB | 0 bytes/s, done.
Resolving deltas: 100% (4070/4070), done.

$ cd glide && make install
go build -o glide -ldflags "-X main.version=v0.12.1-70-gc6e0ac9" glide.go
glide.go:24:2: cannot find package "github.com/Masterminds/glide/action" in any of:
	/usr/local/go/src/github.com/Masterminds/glide/action (from $GOROOT)
	~/go/src/github.com/Masterminds/glide/action (from $GOPATH)
glide.go:25:2: cannot find package "github.com/Masterminds/glide/cache" in any of:
	/usr/local/go/src/github.com/Masterminds/glide/cache (from $GOROOT)
	~/go/src/github.com/Masterminds/glide/cache (from $GOPATH)
glide.go:26:2: cannot find package "github.com/Masterminds/glide/msg" in any of:
	/usr/local/go/src/github.com/Masterminds/glide/msg (from $GOROOT)
	~/go/src/github.com/Masterminds/glide/msg (from $GOPATH)
glide.go:27:2: cannot find package "github.com/Masterminds/glide/path" in any of:
	/usr/local/go/src/github.com/Masterminds/glide/path (from $GOROOT)
	~/go/src/github.com/Masterminds/glide/path (from $GOPATH)
glide.go:28:2: cannot find package "github.com/Masterminds/glide/repo" in any of:
	/usr/local/go/src/github.com/Masterminds/glide/repo (from $GOROOT)
	~/go/src/github.com/Masterminds/glide/repo (from $GOPATH)
glide.go:29:2: cannot find package "github.com/Masterminds/glide/util" in any of:
	/usr/local/go/src/github.com/Masterminds/glide/util (from $GOROOT)
	~/go/src/github.com/Masterminds/glide/util (from $GOPATH)
glide.go:31:2: cannot find package "github.com/codegangsta/cli" in any of:
	/usr/local/go/src/github.com/codegangsta/cli (from $GOROOT)
	~/go/src/github.com/codegangsta/cli (from $GOPATH)
make: *** [build] Error 1
```
Apparently I don't have my go env up to the standard:
```
$ mkdir -p ~/go/src/github.com/Masterminds
$ cd ~/go/src/github.com/Masterminds
$ ln -s ~/development/git/glide
$ make install
go build -o glide -ldflags "-X main.version=v0.12.1-70-gc6e0ac9" glide.go
glide.go:31:2: cannot find package "github.com/codegangsta/cli" in any of:
	/usr/local/go/src/github.com/codegangsta/cli (from $GOROOT)
	~/go/src/github.com/codegangsta/cli (from $GOPATH)
make: *** [build] Error 1
```
After round 2 with codegangsta/cli, glide appears to be installed:
```
$ cd ../glide && make clean install
rm -f ./glide.test
rm -f ./glide
rm -rf ./dist
go build -o glide -ldflags "-X main.version=v0.12.1-70-gc6e0ac9" glide.go
install -d /usr/local/bin/
install -m 755 ./glide /usr/local/bin/glide
```
OK - let's try building cmd again:
```
$ make clean build
CS0884:cmd jberghof$ make clean build 2>&1 | grep "cannot find package" | sort
app/builtin/tokens.go:7:2: cannot find package "github.com/satori/go.uuid" in any of:
app/cmd/log.go:12:2: cannot find package "github.com/spf13/cast" in any of:
app/cmd/ssh.go:13:2: cannot find package "github.com/patrickmn/go-cache" in any of:
app/console/billing.go:11:2: cannot find package "github.com/goware/emailx" in any of:
app/console/billing.go:12:2: cannot find package "github.com/leekchan/accounting" in any of:
app/console/billing.go:9:2: cannot find package "github.com/gliderlabs/comlab/pkg/events" in any of:
app/console/user.go:10:2: cannot find package "github.com/mitchellh/mapstructure" in any of:
app/core/core.go:14:2: cannot find package "github.com/docker/docker/api/types" in any of:
app/core/core.go:15:2: cannot find package "github.com/docker/docker/api/types/container" in any of:
app/core/core.go:16:2: cannot find package "github.com/docker/docker/client" in any of:
app/core/core.go:17:2: cannot find package "github.com/docker/docker/pkg/stdcopy" in any of:
app/core/core.go:18:2: cannot find package "github.com/docker/go-units" in any of:
app/core/core.go:21:2: cannot find package "github.com/pkg/errors" in any of:
app/runapi/web.go:14:2: cannot find package "github.com/gorilla/websocket" in any of:
app/store/dynamodb/cmd.go:10:2: cannot find package "github.com/guregu/dynamo" in any of:
app/store/dynamodb/cmd.go:6:2: cannot find package "github.com/aws/aws-sdk-go/aws" in any of:
app/store/dynamodb/cmd.go:7:2: cannot find package "github.com/aws/aws-sdk-go/service/dynamodb" in any of:
app/store/dynamodb/cmd.go:8:2: cannot find package "github.com/aws/aws-sdk-go/service/dynamodb/dynamodbattribute" in any of:
app/store/dynamodb/com.go:5:2: cannot find package "github.com/aws/aws-sdk-go/aws/credentials" in any of:
app/store/dynamodb/com.go:6:2: cannot find package "github.com/aws/aws-sdk-go/aws/session" in any of:
app/store/dynamodb/migrations.go:14:2: cannot find package "github.com/cenkalti/backoff" in any of:
app/store/dynamodb/util.go:10:2: cannot find package "github.com/aws/aws-sdk-go/aws/awserr" in any of:
cmd/cmd/cmd.go:6:2: cannot find package "github.com/mitchellh/panicwrap" in any of:
lib/access/access.go:7:2: cannot find package "github.com/google/go-github/github" in any of:
lib/access/access.go:8:2: cannot find package "github.com/gregjones/httpcache" in any of:
lib/access/access.go:9:2: cannot find package "golang.org/x/oauth2" in any of:
lib/agentproxy/agentproxy.go:15:2: cannot find package "github.com/gliderlabs/ssh" in any of:
lib/agentproxy/agentproxy.go:16:2: cannot find package "github.com/inconshreveable/muxado" in any of:
lib/agentproxy/agentproxy.go:17:2: cannot find package "golang.org/x/crypto/ssh" in any of:
lib/cli/cli.go:8:2: cannot find package "github.com/spf13/cobra" in any of:
lib/cli/util.go:9:2: cannot find package "github.com/mgutz/ansi" in any of:
lib/crypto/crypto.go:11:2: cannot find package "github.com/gliderlabs/comlab/pkg/com" in any of:
lib/crypto/crypto.go:9:2: cannot find package "golang.org/x/crypto/nacl/secretbox" in any of:
lib/daemon/daemon.go:11:2: cannot find package "github.com/gliderlabs/comlab/pkg/com/viper" in any of:
lib/daemon/daemon.go:15:2: cannot find package "github.com/thejerf/suture" in any of:
lib/docker/docker.go:13:2: cannot find package "github.com/gliderlabs/comlab/pkg/log" in any of:
lib/mailgun/mailgun.go:5:2: cannot find package "gopkg.in/mailgun/mailgun-go.v1" in any of:
lib/sentry/sentry.go:13:2: cannot find package "github.com/maruel/panicparse/stack" in any of:
lib/sentry/sentry.go:9:2: cannot find package "github.com/getsentry/raven-go" in any of:
lib/slack/slack.go:5:2: cannot find package "github.com/nlopes/slack" in any of:
lib/stripe/com.go:5:2: cannot find package "github.com/stripe/stripe-go" in any of:
lib/stripe/stripe.go:6:2: cannot find package "github.com/stripe/stripe-go/client" in any of:
lib/web/com.go:7:2: cannot find package "github.com/facebookgo/httpdown" in any of:
lib/web/service.go:9:2: cannot find package "github.com/gorilla/context" in any of:
lib/web/web.go:11:2: cannot find package "github.com/gorilla/sessions" in any of:
```
Remember reading something about glide being the package manager thingy...
```
$ glide install
.
.
.
```
That looks better but I see some errors telling me to "update."
```
$ glide update && glide install # because why not?
```
Still "cannot find package ... " so I'm accepting failure on my attempt to build from source with a hmmmmm for now.
***
Pulled latest and followed these helpful notes: https://github.com/gliderlabs/cmd/wiki/UserNotes%3Achief
***
```
$ make dep && make build # OOPS -habit - Note: no "dependencies" target
make: *** No rule to make target `dep'.  Stop.
$ make clean && make build
rm -rf build
GOOS=darwin GOARCH=amd64 \
    go build -ldflags "-X main.Version=3f7bcc952a938aa9405a77d2a0557a5cd50dddf9" -o build/darwin_amd64/cmd ./cmd/cmd
cmd/cmd/cmd.go:6:2: cannot find package "github.com/mitchellh/panicwrap" in any of:
	/usr/local/Cellar/go/1.8.1/libexec/src/github.com/mitchellh/panicwrap (from $GOROOT)
	/Users/jberghof/go/src/github.com/mitchellh/panicwrap (from $GOPATH)
make: *** [build/darwin_amd64/cmd] Error 1
```
Still missing dependency packages- either my glide or go install is off.  More troubleshooting later.