## What is Cmd.io and what is it for?

Cmd.io is a service that remotely runs commands and scripts. The primary interface to Cmd.io is SSH, meaning you can use Cmd.io commands from any host with zero configuration. A couple of use cases for Cmd.io include:

 * **CLI utilities as a service.** Example, bring `jq` wherever you go, without installing it.
 * **Avoid installing big CLI programs.** Example, `latex` is huge and difficult to build but used infrequently.
 * **Scripts you can use from anywhere.** Trigger and orchestrate other systems using any language.
 * **Share and control access to automation.** Build tools for your team or Rickroll your friends.

Cmd.io commands can run any x86 64-bit program in a Linux Docker container. However, it's designed for commands and scripts as opposed to long-running daemons. In fact, commands can only run for a limited time before they timeout. So Cmd.io is also not suitable for replacing your shell. Kudos for such a clever idea, though.

Commands are unable to listen on routable ports, which is not common with most commands anyway. In the rare cases you need to, such as debugging with netcat, consider using a tool like [ngrok](https://ngrok.com/).

Another important constraint of commands is that they are stateless. Besides configured environment variables, nothing persists across command runs. If the command makes a file, it will not be there the next time you run it. Utilities that expect files on the filesystem will need to be wrapped so they can receive the file(s) via STDIN. 

## User Notes

We'd love it if you took notes about your experience getting started and then using Cmd.io. You can then share on [UserNotes](UserNotes) and we can use them as living documents to improve the experience. Also, if something is wrong on this page or any other, feel free to edit this wiki!

## First time access

> This document is currently for the alpha release channel (alpha.cmd.io) ... any accidental references to the cmd.io domain should be read as alpha.cmd.io

Cmd.io uses your GitHub user for authentication. It also relies on the public keys stored with your GitHub account. If you haven't uploaded a public key to GitHub, you can easily add one in Settings under [SSH and GPG keys](https://github.com/settings/keys).

Now you can connect to Cmd.io over SSH:

```
$ ssh progrium@alpha.cmd.io
Usage:
  ssh <user>@cmd.io [command]

Available Commands:
  :access     Manage command access
  :create     Create a command
  :admins     Manage command admins
  :create     Create a command
  :delete     Delete a command
  :edit       Edit a command
  :env        Manage command environment
  :ls         List installed commands
  :tokens 

Use "[command] --help" for help about a meta command.
```

If you're using a local user with the same username as your GitHub username, SSH will use it by default. If not, you can also avoid specifying a username with some configuration added to your `~/.ssh/config` file:

```
Host alpha.cmd.io
    User progrium
```

## Making a command

> If you're looking for docs on `:add`, see [AddCommand](https://github.com/gliderlabs/cmd/wiki/AddCommand)

When you start, the only commands available will be the builtin commands. Builtin commands are prefixed with `:`. Builtin commands deal with managing your Cmd.io commands. For example, we can create a command with `:create`. First, we have to create a Cmd script locally to feed into it. Let's make a `hello.cmd` file:

```
#!cmd alpine bash
#!/bin/bash
echo "Hello world!"
```

You'll notice this looks like a standard shell script with the addition of an extra shebang line. This tells Cmd.io how to build the environment for the command. The first argument `alpine` is the distro, Alpine Linux, which is currently the only supported Linux distro. Any following arguments are packages to install. You can search for packages [based on name](http://pkgs.alpinelinux.org/packages) or [based on contents](http://pkgs.alpinelinux.org/contents).

Let's create the command from the script:
```
$ cat hello.cmd | ssh alpha.cmd.io :create hello
Creating command... done
```
Now we can run it:
```
$ ssh alpha.cmd.io hello
Hello world!
```

### Commands based on existing utilities

If you want to build a command based on an existing Alpine package, you can just install it and then specify it as the "interpreter" (in this case it's acting as an "entrypoint"). No need to specify a full path, but you can if you want. Here's a script to make a [jq](https://stedolan.github.io/jq/) command:

```
#!cmd alpine jq
#!jq
```
Create the command as usual, let's say that above was called `jq.cmd`:
```
$ cat jq.cmd | ssh alpha.cmd.io :create jq
```

If you're unfamiliar with Alpine, the easiest way to interactively experiment with it is using Docker. The official `alpine` image is the same image used by Cmd.io. Here's how you'd jump into an Alpine shell in Docker:
```
$ docker run -it alpine sh
```

## Configuring commands

Some of the real power in Cmd.io comes from what you can do with other builtin commands. You can see all the commands with `ssh alpha.cmd.io :help`.

You can explore `:access` and `:admins` on your own. In short, `:access` lets you share a command with others by adding and removing GitHub usernames. They can run it prefixed with your username and a slash. For example, if I shared `jq` with you, you could run it with `ssh cmd.io progrium/jq`. 

Tokens can also be created to provide access to commands without an account. These are required to use the Run API. Read [this post](https://medium.com/cmd-io/shell-scripts-run-via-secure-web-api-9a59642ee460) to learn how to use the Run API and tokens.

The difference between access and admins is that admins perform these builtin commands on the command just like you. Users with access don't. A useful dynamic this allows is storing credentials in configuration, and users with just access can use your commands that use those credentials, but aren't able to see the credential themselves. 

> **However, if there is a way to display the environment in your command, those credentials will be plainly visible. Use at your own risk.**

### Setting environment variables

Let's look at the `:env` builtin command help:

```
$ ssh alpha.cmd.io :env --help
Manage command environment

Usage:
  ssh <user>@cmd.io :env <name>

```

This help is not terribly helpful yet. It should say:
```
Usage:
  ssh <user>@cmd.io :env <name> [set|unset] [key=value]...

```

So we can set an environment variable such as `FOOBAR` with the value `foobar` on the `hello` command with:
```
$ ssh alpha.cmd.io :env hello set FOOBAR=foobar
```
We can see all environment set with:
```
$ ssh alpha.cmd.io :env hello
```

## What now?

Now have fun! Hopefully you took notes during this process that you can add to [UserNotes](UserNotes). We'd love a record of your feedback. Keep taking notes about your experience and perhaps use them to document clever uses or patterns you discover.

See you in Slack!
