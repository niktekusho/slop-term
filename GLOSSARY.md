# Glossary

**Saved session**: The stored settings for one thing the user opens Tabs from, kept in a folder in the tree. It is either an SSH session in the Managed config (host, port, user, auth method) or a Local shell session. There is no limit on how many exist.

**Local shell session**: A Saved session that opens a shell on this machine instead of an SSH connection: a shell kind, a WSL distro for WSL, an optional start folder and an optional command to run. It syncs like any Saved session, but opens only on a machine that has its shell.

**Session kind**: Whether a Saved session is an SSH session or a Local shell session. It is fixed when the session is created.

**Shell kind**: The shell a Local shell session or unsaved Tab runs: `pwsh`, `powershell`, `cmd`, `wsl`, `zsh` or `bash`. The user can change it in an edit.

**Session colour**: An optional colour, picked from a fixed list, that the user gives a Saved session to recognise it at a glance, for example red for production hosts. Its Tabs show it. It is only a visual tag and changes nothing about how the session behaves.
_Avoid_: tab colour, sensitive flag

**Tab**: A connection or shell opened from a Saved session, from a Hand-written host, or as an unsaved local shell picked from the shells this machine has. One Saved session can have several Tabs open at once. A Tab stays open after its connection drops or its shell exits, until the user reconnects or closes it.

**SFTP pane**: The file browser beside a Tab, in the same window, showing the files of the remote host that Tab is connected to. It belongs to the Tab, so a local shell Tab running `ssh` can have one too.
_Avoid_: file browser, SSH-browser, SFTP browser

**SSH config**: The user's standard OpenSSH config file (`~/.ssh/config`). Other SSH tools read the same file. Each `Host` entry with a concrete alias is a host the user can open; pattern entries such as `Host *` are defaults, not hosts.

**Managed config**: The OpenSSH-format file the app owns, included from the SSH config. Saved sessions created in the app live here. It is synced between machines.

**Hand-written host**: A concrete `Host` alias in the user's own SSH config rather than the Managed config. It is not a Saved session: the user can open Tabs from it, but the app stores nothing about it and edits nothing until the user moves it into the Managed config.

**Sidecar file**: A file next to the Managed config that holds what OpenSSH config cannot express: folders, Credential references, Session colours, and every Local shell session. It never contains secrets.

**Credential provider**: A source the app reads secrets (password or key passphrase) from and saves them to. The OS keychain is one; an external password manager is another. A provider may refuse writes.

**Credential reference**: What a Saved session stores instead of a secret: which Credential provider to ask, the id of the entry there, and whether the secret is a password or a key passphrase. A Saved session has at most one; several Saved sessions can point at the same entry.

**Saved key passphrase**: The passphrase of one key file, saved on one machine for every Saved session that uses that key. It belongs to the key, not to a Saved session, so it is not a Credential reference and does not sync.
_Avoid_: key credential, second reference

**Key login setup**: The action that puts a public key in the host account's `authorized_keys` and points the Saved session at that key, so later logins skip the password. It adds one line and removes no line it did not add itself, because many host accounts are shared.
_Avoid_: ssh-copy-id, key install

**Key login offer**: The question shown in a Tab after a password login, asking whether to run Key login setup for that Saved session. The user can accept it, put it off until the app restarts, or decline it for that Saved session on this machine.
_Avoid_: key prompt, key popup
