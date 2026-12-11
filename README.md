# DSH SSH

An SSH plugin for the DeepSeek Harness (DSH) that allows an agent to execute commands on a remote server.

The plugin provides three tools: command execution, connection checks, and configuration management. Remote command execution requires an explicit approval decision for each invocation.

## Features

- Execute remote commands over SSH.
- Request user approval before executing each command.
- Authenticate using SSH public keys.
- Support ssh-agent and encrypted private keys.
- Configure host key verification policy.
- Capture stdout and stderr separately.
- Limit captured output and use spill files for additional output.
- Configure connection and command timeouts.
- Manage plugin settings through a dedicated tool.

## How it works

Each execution opens a new SSH connection and runs a single command without allocating a remote terminal.

Before starting the SSH client, the plugin requests approval through the DSH approval service. The request includes the target server and the command line.

The plugin proceeds only when the approval service returns `allowed-once`. Other approval outcomes prevent the execution from proceeding.

Each invocation is independent. Shell state such as the current working directory, exported variables, and running interactive programs does not persist between calls.

For commands requiring multiple operations, use a compound command line.

## Tools

| Tool | Description |
|---|---|
| `ssh_exec` | Executes a command on the configured SSH server after requesting approval. |
| `ssh_check` | Runs a fixed diagnostic command to check SSH connectivity and authentication. Requires approval. |
| `ssh_configure` | Reads or updates this plugin's configuration. Does not execute commands on the remote server. |

### `ssh_exec`

Accepts a command line and an optional timeout.

The command is passed to the remote login shell as a single SSH command argument.

The result includes:

- Target server.
- Executed command.
- Exit code.
- Terminating signal, if available.
- Standard output and standard error.
- Output truncation status.
- Spill file path, if provided by the subprocess service.
- Execution duration.
- Timeout and cancellation status.

A non-zero exit code is returned as a command result rather than automatically treated as a plugin error.

### `ssh_check`

Runs the following fixed diagnostic command:

`echo __DSH_SSH_OK__; id 2>/dev/null; uname -a 2>/dev/null`

It can help verify that the server is reachable, authentication succeeds, and remote commands can be executed.

The diagnostic requires the same approval process as `ssh_exec`.

### `ssh_configure`

Reads or updates the plugin's own settings.

Calling it without arguments returns the current effective configuration. Supplied fields are updated while omitted fields remain unchanged.

Configuration changes require the DSH configuration editor service.

## Configuration

The plugin row ID is `ssh-remote`.

Settings can be changed through `ssh_configure` or directly in the plugin row's `config` block using a profile patch.

The plugin does not declare a configuration schema. Consequently, the settings interface displays stored configuration as raw JSON rather than generating a dedicated form.

All fields are optional at the configuration level. Missing or invalid numeric values are normalized to their defaults or configured bounds.

| Field | Default | Description |
|---|---|---|
| `host` | Empty | DNS name or IP address of the SSH server. |
| `port` | `22` | SSH server port. Range: 1–65535. |
| `user` | Empty | Remote SSH username. |
| `privateKeyPath` | Empty | Private key file path. Supports `~/` expansion. |
| `passphraseRef` | Empty | Credential reference containing the private key passphrase. |
| `hostKeyPolicy` | `accept-new` | SSH host key verification policy. |
| `connectTimeoutSec` | `15` | TCP connection timeout in seconds. |
| `commandTimeoutSec` | `120` | Default command timeout in seconds. |
| `maxOutputBytes` | `262144` | Maximum captured output per stream before spill handling. |
| `sshExecutable` | `ssh` | OpenSSH executable name or path. |

A host and username must be configured before connecting.

### Host key policies

Two policies are supported:

- `accept-new`: accepts and records an unknown host key on first connection. Subsequent connections reject changed host keys.
- `strict`: requires the host key to already be present in the SSH known-hosts database.

`accept-new` does not independently verify the identity of a server during its first connection. For environments requiring pre-established host identity, use `strict`.

## Authentication

The plugin configures SSH to use public-key authentication only.

It disables password and keyboard-interactive authentication and prevents SSH from waiting for an interactive password prompt.

Supported authentication methods:

### ssh-agent

The recommended option.

Leave `privateKeyPath` and `passphraseRef` empty if the appropriate identity is already available through ssh-agent or the default SSH identity files.

### Private key without a passphrase

Set `privateKeyPath` to the private key file.

### Private key with a passphrase

Set both `privateKeyPath` and `passphraseRef`.

The credential reference is resolved through the DSH credentials service. If resolution does not provide a value, the plugin also checks the process environment for a variable with the same name.

When a passphrase is available, the plugin creates a temporary askpass helper for the SSH invocation and removes its temporary directory when the invocation finishes.

Askpass behavior depends on the local OpenSSH implementation and operating system. If it does not work on a particular platform, ssh-agent can be used instead.

## Execution details and limitations

- Each tool invocation starts a separate SSH client process.
- No remote terminal is allocated.
- Remote shell state does not persist between invocations.
- Commands are executed by the remote login shell.
- SSH behavior may also be affected by the host's OpenSSH configuration.
- stdout and stderr are captured separately.
- Output exceeding the capture limit may be written to a spill file. The subprocess service also applies a limit to spill data, so complete output is not guaranteed for arbitrarily large streams.
- The configured `commandTimeoutSec` is the default timeout. `ssh_exec` also accepts an optional per-call timeout, capped at 30 minutes.
- The subprocess service controls process termination and output collection.

## Security considerations

The plugin uses the DSH approval service before remote command execution. Only an `allowed-once` response permits execution to proceed.

If the approval service is unavailable, the request cannot be routed through an agent, or approval is rejected or cancelled, the plugin does not intentionally start the SSH command.

The command is passed as a separate SSH argument after `--`, rather than being inserted into the local SSH client's option list.

Host and username values are checked before being used to construct the connection target.

The plugin does not restrict which commands can be executed remotely. An approved command can perform administrative operations or modify the remote system, depending on the permissions of the configured SSH account.

Use an appropriately restricted remote account and review commands before approving them.

The plugin's security behavior has not been independently audited.

## Requirements

The composing DSH profile must provide:

- `tools` — tool registration.
- `approval` — user approval requests.
- `subprocess` — SSH process execution.
- `credentials` — optional credential resolution.

The following services are also used when available:

- `workingDirectory` — determines the local working directory for the SSH process.
- `configEditor` — allows the plugin to update its own configuration.

An OpenSSH client must be installed on the host running DSH, and the configured SSH server must be reachable.

## About this project

The task and requirements were defined by Novogodnich. The implementation was generated with the assistance of DeepSeek Harness (DSH) itself.

This project is an example of AI-assisted software development.
