# DSH SSH

A plugin for the DeepSeek Harness (DSH) that lets the agent run commands on a remote server over SSH — but only after the user explicitly approves each command.

## How it works

One command per SSH connection. A command can only be spawned after the user has approved **that exact** command line in the approval card. There is no bypass: the plugin asks `ctx.approval` for every command and refuses to spawn anything unless the answer is `allowed-once`.

## Tools

| Tool | Purpose |
|---|---|
| `ssh_exec` | Run one command line on the configured server. The approval card shows the exact command; a rejection, cancellation, or missing approval service fails the call. |
| `ssh_check` | Authenticate end to end by running one fixed read-only diagnostic (`echo __DSH_SSH_OK__; id; uname -a`), with the same approval as any other command. |
| `ssh_configure` | Read or update this plugin's own settings. Changes no server state, and every command still needs its own approval. |

Each call opens a new SSH connection without a terminal, so `cd`, exported variables, and interactive programs do not persist between calls. Use a single compound command line instead of a shell session.

## Settings

The row id is `ssh-remote`. Call `ssh_configure` (the agent can do it for you), or write the same fields into the row's `config` block in the profile patch and reload the row. The plugin declares no configuration schema, so the settings page shows the stored values as raw JSON rather than a generated form. Every field is optional; missing fields fall back to the defaults below.

| Field | Default | Meaning |
|---|---|---|
| `host` | empty | DNS name or IP address. The tools fail with `SSH_NOT_CONFIGURED` until it is set. |
| `port` | `22` | SSH port, 1-65535. |
| `user` | empty | Remote user name. |
| `privateKeyPath` | empty | Private key file; `~/...` is expanded. Empty uses ssh-agent and the default identity files. |
| `passphraseRef` | empty | Credential reference such as `SSH_KEY_PASSPHRASE` holding the key passphrase. Empty means the key has no passphrase or ssh-agent already holds it. |
| `hostKeyPolicy` | `accept-new` | `accept-new` records the host key on first use and refuses a changed key; `strict` requires the key to be known already. |
| `connectTimeoutSec` | `15` | TCP connect timeout passed to SSH. |
| `commandTimeoutSec` | `120` | Default and maximum timeout for one command. |
| `maxOutputBytes` | `262144` | Per-stream capture limit. Larger output is truncated and the complete stream is written to a spill file whose path is returned. |
| `sshExecutable` | `ssh` | Client resolved through the host's executable lookup. |

## Credentials and authentication

Only public-key authentication is enabled: the plugin passes `PreferredAuthentications=publickey`, `PasswordAuthentication=no`, and `KbdInteractiveAuthentication=no`, so the client can never fall into an interactive password prompt that nobody can answer.

- **ssh-agent (recommended).** Leave `passphraseRef` empty and load the key into the agent once. Works without storing a passphrase anywhere in DSH.
- **Key without passphrase.** Set `privateKeyPath` only.
- **Key with passphrase.** Set `passphraseRef` to a credential reference whose value DSH resolves (the credentials store, or an environment variable of the same name) and also set `privateKeyPath`. The plugin writes a temporary askpass helper in the system temporary directory, uses it for that one connection, and deletes it afterwards. If the local OpenSSH build does not honour `SSH_ASKPASS` on this platform, authentication fails with SSH's own message — use ssh-agent instead.

## Security model

- Every remote execution — including `ssh_check` — passes through one approval request whose `reason` contains the target and the exact command, so the card cannot describe a different command than the one that runs.
- The approval service rejects every request deterministically when the session's approval policy is `never`; an aborted or unavailable channel also fails closed. In all of those cases nothing is spawned.
- Host and user values are validated before they reach the command line, and the remote command is passed as one argument after `--`, so it cannot be reinterpreted as an SSH option.
- Settings are not secrets except `passphraseRef`, which names a credential rather than holding its value.

## Requirements

- An OpenSSH client on the host that runs DSH (`ssh`), plus a reachable server.
- The `tools`, `approval`, `subprocess`, and `credentials` services in the composing profile; `workingDirectory` and `configEditor` are used when available.

## About this project

The plugin was written by the DeepSeek Harness (DSH) itself.