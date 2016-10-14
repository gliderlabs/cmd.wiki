## Feature Roadmap

The goal of Cmd.io is to find a stable, "done" state. No easy task for software. We do this by keeping the scope small. But to make it a powerful building block, a lot of features are geared towards new ways to interface with the core functionality.

### HTTP interface

Initially an HTTP endpoint with optional streaming to run commands and get the output over HTTP. That means you can use `curl` when SSH is not available. It also means you can start using your commands as a sort of API endpoint, making them easier to integrate in other systems. Use them as webhook handlers.

### Web UI

Basic command management UI, but also being able to run commands in a virtual terminal from the browser.

### Builtin Docker

Optionally have commands come with their own Docker Engine instance. It would also be stateless, but allows you to perform Docker operations from your command, like builds and pushes, but also use or run programs in Docker for the duration of the command.

### Groups (or Organizations)

Command namespace dedicated to a group, shared by multiple users. Great for teams.

## Feature Requests

 * Client that uploads current directory to command automatically
 * Add your items here!

## Community Roadmap

### Source Release, User Deploys

### Open Invite Beta

### Operations Console
