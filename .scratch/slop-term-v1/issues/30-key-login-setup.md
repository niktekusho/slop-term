# Key login setup

Type: grilling
Status: resolved
Assignee: niktekusho
Blocked by:

## Question

Should the app put a public key in a host's `authorized_keys` and point the Saved session at it, so later logins skip the password? "Saving passwords typed for `ssh <host>`" left this out of v1. Many of the user's host accounts are shared with other people, who would see the key and could be affected by changes to the file. The user installs keys by hand today, with `cat ~/.ssh/id_ed25519.pub | ssh <host> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"`.

## Answer

Decided with the user on 2026-11-13, and extended on 2026-12-01 (points 7, 9 and 12 to 14). Terms: Key login setup, Key login offer and Saved key passphrase (`GLOSSARY.md`).

1. Only Managed Saved sessions get Key login setup, because it writes `IdentityFile`. On a Hand-written host the place for it says "Move <alias> into slop-term to set up key login". A local shell Tab running a typed `ssh` gets nothing.
2. The Key login offer is a "Key login?" chip in the Tab's header bar. It covers no terminal output. Clicking it opens a popover with the choices **Set up key login…**, **Not now** and **Never for this host**.
3. The offer shows after the same logins that get a save offer: `password`, or `keyboard-interactive` with exactly one hidden prompt in one round, from a typed, keychain or KeePass password. A TPM password never gets the offer, because a TPM entry nearly always means a shared account. Key, agent and 2FA logins never get it.
4. The offer shows only when a new Tab opens. A reconnect leaves it as it is. Only one Tab of a Saved session shows it at a time.
5. "Not now" lasts until the app quits and lives in memory. "Never for this host" lives in the per-machine `settings.json`, keyed by alias. The user doesn't mix work and personal machines, so it doesn't need to sync.
6. The header bar has a lock icon, or a key icon after a key login. Its popover says how the Tab logged in, for example "Logged in with key ~/.ssh/id_ed25519 (agent)" or "Logged in with password (keychain)", and shows the accepted host key. Unless the Tab logged in with a key, the popover also has "Set up key login…". This is the only way to start setup by hand, and the way back after "Never". There is no Tab menu entry and no undo setting.
7. The setup dialog asks "Use an existing key" or "Create a new key", with neither preselected. Existing keys are the `~/.ssh/*.pub` files that have a private key next to them, shown with type and fingerprint, and marked when the agent holds them. A key that exists only in the agent isn't listed, because `IdentityFile` needs a path. A new key is ED25519 and has no passphrase, and the dialog says so. It is saved in `~/.ssh` under a name the user can edit, with no required prefix. The field starts as `id_ed25519_<alias>` and takes a file name, not a path. If the private key or its `.pub` file exists, the dialog says so and **Add key** stays disabled until the name changes. Names SSH uses itself, such as `config`, `known_hosts` and `authorized_keys`, are refused even when the file is missing. The app never overwrites a file. A key made for one host can be picked as an existing key on others, so one key per customer needs no extra feature.
8. The dialog shows the target account, `~/.ssh/authorized_keys`, and the exact line it will append, ending with the comment `<local user>@<machine> slop-term <date>`. **Add key** runs a checklist like Test's, and the first failure shows its reason.
9. Every step except the test login and the local ones runs on the Tab's connection. Before the first step, an existing key with a passphrase that the agent doesn't hold has to unlock (point 12). The steps are:
   1. **Host accepts key logins.** The host must list `publickey` among its auth methods. A public-key query, which needs no signature, finds whether the host already accepts the key: if it does, the append is skipped. Home, `~/.ssh` and `authorized_keys` must not be writable by group or others, since sshd's `StrictModes` would ignore the file. A failure here changes nothing and names the fix, for example `chmod 700 ~/.ssh`.
   2. **Created the key**, for a new key only.
   3. **Append the line.** Create `~/.ssh` (700) and `authorized_keys` (600) if they are missing. Never rewrite or reorder the file.
   4. **Log in with only that key.** A second connection presents the Tab's accepted host key and offers only the chosen key. If the host refuses it, the app removes the exact line this run added and nothing else, and says so. The likely causes it names are `AuthorizedKeysFile` pointing elsewhere, or a rule that blocks key logins for the account.
   5. **Update the Saved session.** Write `IdentityFile <key>` and `IdentitiesOnly yes`. The Credential reference stays, so a machine without the key file falls back to the password. A config write conflict leaves the Saved session unchanged and says the key works, so running setup again finishes the job.
10. The app now follows `IdentitiesOnly yes`: it offers only the `IdentityFile` keys, from the file or from agent keys that match them, as OpenSSH does. Before this, the app offered every agent key first and ignored the option.
11. A new key isn't added to the agent. It has no passphrase, so the agent adds nothing. The agent offers its keys to every host without `IdentitiesOnly`, and on Windows it keeps a key after its file is deleted.
12. An existing key can have a passphrase. If the agent doesn't hold the key, setup uses its Saved key passphrase. With none saved, or one that doesn't unlock the key, the dialog asks for it, with "Save in keychain on this machine" ticked. The app checks that the passphrase unlocks the key before it changes the host, and saves it only after the test login works. Unticked, the app asks in each new Tab while the agent doesn't hold the key.
13. A Saved key passphrase belongs to a key file on one machine. It lives in the OS keychain, separate from any Credential reference, and nothing about it syncs. Every Managed Saved session that uses the key file can use it.
    - On connect, a passphrase Credential reference comes first, as before. Otherwise the app uses the Saved key passphrase. If that is missing or wrong, the app asks and offers to save or update it.
    - A Saved session with no Credential reference follows the same rule, so saving a passphrase from its login prompt no longer takes its one reference. That prompt saves to the keychain only. "Set secret…" can still save a passphrase to KeePass as a Credential reference.
    - The SFTP pane's transfer connections use it too, and never ask.
    - Deleting a Saved session never deletes it, because other hosts may use the key. The user removes it in the OS keychain.
14. Next to the passphrase field, "Use the SSH agent instead" opens steps inside the dialog, with a Copy button per command and "Check again". The app runs none of the commands. This is low priority and has its own build ticket. On the user's work laptop the Windows `ssh-agent` service is disabled, and enabling it needs admin rights the user doesn't have, so setup can't depend on an agent.

Rejected: a modal popup or a full-width strip for the offer, since both get in the way of the shell the user just opened. A Tab menu entry next to the lock popover, which would be two ways to start the same thing. Reading `/etc/ssh/sshd_config` to predict `AuthorizedKeysFile`: `Match` blocks and includes make it wrong, and `sshd -T` needs root. Syncing "never" in the Sidecar file. Accepting a key with a passphrase only when the agent holds it, which can't work on the work laptop. Two Credential references per Saved session, which changes the Sidecar format, the Saved session dialog and the delete rules, and repeats the same reference on every host. Replacing the password reference with the passphrase, because the password is the fallback. A passphrase for new keys in the first version: the user doesn't share keys, and can make one with `ssh-keygen` and pick it as an existing key.

Prototype: `.scratch/key-login-prototype/index.html`, variant D, with the setup dialog and its failure outcomes. It moves to a throwaway branch once build ticket 27 lands. It predates points 12 to 14 and the editable key name, so it shows neither.
