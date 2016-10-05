User notes are notes you take as a user of cmd.io to share with the community. 

## Getting started

First: I had to update my Github keys, per the [Github ssh settings page](https://github.com/settings/keys). I also updated my .ssh/config file.

Second: there don't seem to be currently any default installed commands, not even a "help" command.

```
Edwards-MacBook-Air:.ssh emv$ ssh alpha.cmd.io :ls

Installed Commands:

```

Third: after I read for a while, I wanted to explore what other people had published and shared.

Fourth: after following the examples, it was easy to get `jq` into the system. So far so good.

## Installing a non-trivial command

I want to get an AWS CLI command, e.g. like https://github.com/xueshanf/docker-awscli so that I can run Amazon administration tasks. This requires careful understanding of how credentials are packaged up and shared (or not shared).

Following the instructions I get this set up. Now, where do the creds live? 

```ssh_exchange_identification: Connection closed by remote host``` is an error message, caused temporarily by an SSH bug which has been addressed.

## Sharing your work

Now that I have this awscli command loaded, how do I share with others? Cf the help text

```
emv$ ssh alpha.cmd.io awscli:access --help
Manage command access
Usage:
  awscli :access
```

## Can you install a secret and also share a command?

Tried to build a few secrets into `awscli` to allow me to do tasks that require access, e.g. dropping data into AWS IOT via the `aws iot-data` command.  However I was stopped for the day with

```
emv$ ssh alpha.cmd.io awscli:config set foo=bar
ssh_exchange_identification: Connection closed by remote host
```

Til next time!
