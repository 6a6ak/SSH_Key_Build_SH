# SSH Key Builder

SSH Key Builder is an interactive Bash script for setting up key-based login from your computer to an Ubuntu SSH server. It generates a new RSA 4096-bit key pair locally, installs only the public key on the server, verifies login with the new key, and saves a memorable SSH connection alias.

The private key is never copied to the server.

## Requirements

- **Windows:** [Git for Windows](https://gitforwindows.org/), including Git Bash.
- **Linux/macOS:** Bash, OpenSSH client tools (`ssh` and `ssh-keygen`), and standard command-line utilities.
- **Server:** A reachable Ubuntu SSH server, a valid username, and a working initial authentication method (for example, the account password).

Open a terminal in the project directory.

## Quick start

### Windows

From PowerShell (including the VS Code PowerShell terminal), run Git Bash explicitly if Git for Windows is installed in its default location:

```powershell
& "C:\Program Files\Git\bin\bash.exe" ./sshkey_builder.sh
```

From Git Bash:

```bash
bash sshkey_builder.sh
```

### Linux and macOS

```bash
bash sshkey_builder.sh
```

On any supported platform, you can also supply the server address, username, and key name as arguments to Bash:

```bash
bash sshkey_builder.sh server.example.com ubuntu office_key
```

Replace the example host, username, and key name with your own values. The name must be new: the script does not overwrite or reuse an existing key pair.

## What happens during setup

1. The script asks for any missing server address, SSH username, and key name.
2. It validates the inputs and checks that the key files and SSH alias do not conflict with existing ones.
3. It generates a fresh RSA 4096-bit key pair under `~/.ssh/`. In an interactive terminal, you can choose to protect the private key with a passphrase.
4. It connects to the server using SSH and adds the public key to the account's `~/.ssh/authorized_keys`. Existing entries are preserved, and an identical key is not added twice.
5. It tests a connection using the newly generated private key, disabling the user's SSH configuration and SSH agent for that verification and specifying public-key authentication. It runs `true` on the server and stops if the verification fails.
6. Only after successful verification, it registers a local SSH alias for the new key and opens an interactive SSH session. Run `exit` to return to your original terminal.

The initial installation may prompt for the server password. On first contact, confirm the server's host key only after checking its fingerprint using a trusted source.

## Where are my keys?

For the example key name `office_key`, the script creates or updates the following files:

| File | Purpose |
| --- | --- |
| `~/.ssh/office_key` | Private key. Keep it on your computer and never share it. |
| `~/.ssh/office_key.pub` | Public key. This is the key installed on the server. |
| `~/.ssh/config` | Local SSH configuration containing the connection alias. |
| Server's `~/.ssh/authorized_keys` | Authorized public keys for the remote account. |

On Windows, Git Bash normally uses `C:\Users\<WindowsUsername>\.ssh\`. Run `echo "$HOME/.ssh"` in Git Bash if you are unsure where the keys are stored.

From PowerShell, you can open the default folder using:

```powershell
explorer "$env:USERPROFILE\.ssh"
```

The key name is also used as the SSH alias and public-key comment. Use 1–80 letters, digits, hyphens, or underscores, starting with a letter or digit. Windows-reserved device names are rejected.

## Connect again

After a successful setup, connect using the short name:

```bash
ssh office_key
```

The script saves an entry like this in your local SSH configuration:

```sshconfig
Host office_key
    HostName server.example.com
    User ubuntu
    IdentityFile ~/.ssh/office_key
    IdentitiesOnly yes
```

You can also connect directly without using the alias:

```bash
ssh -i ~/.ssh/office_key -o IdentitiesOnly=yes ubuntu@server.example.com
```

## Key handling and errors

- Existing private or public key files are never overwritten. Choose a different name if either file already exists.
- A conflicting SSH alias is rejected rather than overwritten.
- The script sets the private key's file permissions to mode 600 using `chmod`. On the server it sets the SSH directory to mode 700 and `authorized_keys` to mode 600.
- In an interactive terminal, answer yes at the passphrase prompt to protect the new key. Noninteractive runs create a key without a passphrase.
- OpenSSH may prompt to unlock an encrypted private key. Do not share that passphrase or the private key.
- Errors stop execution with a nonzero exit status. If setup fails after generating or installing the key, the files or remote authorization may still exist; inspect them before retrying. The script does not automatically roll back these changes.
- Avoid simultaneous installations against the same remote account.

## Troubleshooting

**PowerShell launches WSL instead of Git Bash:** If you see `execvpe /bin/bash failed`, use the explicit Git Bash command in the Windows instructions.

**Git Bash cannot be found:** Check that Git for Windows is installed and adjust the executable path if needed.

**Key or alias already exists:** Choose a different key name. Do not delete an existing key unless you know it is no longer needed.

**Key-based login verification fails:** Check the server address, account, SSH access, and server-side authorization. An alias is not newly registered unless verification succeeds. The existing local keys are not silently replaced.

## Tests

Run the local regression suite from the project directory:

```bash
bash tests/test_builder.sh
```

The tests use real temporary SSH keys and a simulated SSH program. They check key generation and naming, preservation of existing keys and remote authorized-key entries, refusal to overwrite files or conflicting aliases, SSH configuration registration, invalid inputs, interactive setup, and failure handling.

These are local regression checks, not a live-server integration test. A real network connection must be tested separately on an authorized SSH server.
