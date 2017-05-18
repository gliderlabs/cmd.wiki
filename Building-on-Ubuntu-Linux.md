I know all the cool kids are using macs but I still use Linux and wanted to try cmd out. The experience was less than optimal on my Ubuntu system, but I get it there are extra things I need to do. There are dependencies that I will try to outline here and make pull requests to resolve when I get a chance.

Things I had to add to my system:
* Go (Duh right? But specifically what version is minimum? And is it possible to have make install for both mac and linux?)
  * Because I didn't have glide installed `make build` command failed complaining about go packages not existing. I manually ran `go get` the dependencies by hand to resolve. 
* hugo (Could not build www-dev without `apt-get install hugo`)
* docker (I have an "edge" version installed and `make build` fails with
```../github.com/gliderlabs/cmd/lib/docker/docker.go:19: undefined: client.DefaultVersion``` how to resolve?)
    * docker version 17.05.0-ce is the latest edge version for the linux community edition.
* docker-compose (I was not able to `make test-env` without docker-compose)
* glide (According to apt-cache the package is golang-glide) Update `make setup` still fails with: ```[ERROR] Export failed for github.com/getsentry/raven-go: Error while exporting submodule sources```

Not trying to complain just want to get this to build on my system. I haven't spent a lot of time with it and maybe I missed a document on how to get a dev environment set up for Linux. If there is such a document please link me and I will read it.


