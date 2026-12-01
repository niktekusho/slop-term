# 26 — Key login setup

**What to build:** A lock icon in the Tab's header shows how the Tab logged in and opens Key login setup. Setup adds a public key to the host account, proves that the key works, then points the Saved session at it.

**Spec:** [Spec: slop-term v1](../../slop-term-v1/spec.md), stories 150 to 152, and "Key login setup" under Implementation Decisions. Decision: [Key login setup](../../slop-term-v1/issues/30-key-login-setup.md), points 1, 6 to 9 and 11 to 13. Look: `.scratch/key-login-prototype/index.html`, variant D, which predates the passphrase field and the editable key name.

**Blocked by:** 25 — Saved key passphrase

**Status:** ready-for-agent

## Lock popover

- [ ] The header of an SSH Tab has a lock icon, or a key icon after a key login. Its popover shows the login method and its source, for example "Logged in with key ~/.ssh/id_ed25519 (agent)" or "Logged in with password (keychain)", and the accepted host key.
- [ ] On a Managed Saved session, the popover has "Set up key login…" unless the Tab logged in with a key. On a Hand-written host it says "Move <alias> into slop-term to set up key login". A local shell Tab running a typed `ssh` has no lock icon.

## Dialog

- [ ] The choices are "Use an existing key" and "Create a new key", with neither preselected. The dialog shows the target account, `~/.ssh/authorized_keys` and the exact line to add, whose comment is `<local user>@<machine> slop-term <date>`.
- [ ] Existing keys are the `~/.ssh/*.pub` files with a private key next to them, with type and fingerprint, and a mark when the agent holds them.
- [ ] A key with a passphrase that the agent doesn't hold uses its Saved key passphrase. If that is missing or doesn't unlock the key, the dialog asks, with "Save in keychain on this machine" ticked. The passphrase must unlock the key before anything changes on the host, and is saved only after the test login works.
- [ ] A new key is ED25519 with no passphrase, and the dialog says so. It goes in `~/.ssh` and isn't added to the agent. Its name starts as `id_ed25519_<alias>`, can be fully replaced, and needs no prefix.
- [ ] **Add key** is disabled, with the reason shown, for an empty or invalid file name, a path, a name SSH uses itself (including `config`, `known_hosts` and `authorized_keys`), or a name whose private key or `.pub` file exists. The back end checks the name again and creates both files without overwriting, even if one appears after the dialog's check.

## Checklist

The checklist shows these steps in order and stops at the first failure with its reason. The host steps use the Tab's connection, except for the test login.

- [ ] **Host accepts key logins:** the host lists `publickey`, and a query without a signature finds whether it already accepts the key. Home, `~/.ssh` and `authorized_keys` must not be writable by group or others. A failure changes nothing on the host or this machine and names the fix, for example `chmod 700 ~/.ssh`.
- [ ] **Create the key:** for a new key only.
- [ ] **Append the line:** skipped when the host already accepts the key. Otherwise it creates `~/.ssh` (700) and `authorized_keys` (600) if they are missing. It only appends, and starts a new line first if the file doesn't end with one.
- [ ] **Log in with only that key:** a second connection requires the Tab's accepted host key and offers no other key or method. If the host refuses the key, the app removes only the line this run added. The message says whether the removal worked, and names an `AuthorizedKeysFile` elsewhere or a rule that blocks key logins as likely causes. If the append was skipped, it removes nothing.
- [ ] **Update the Saved session:** writes `IdentityFile` with a `~/.ssh/` path and `IdentitiesOnly yes`, and keeps the Credential reference. On a config conflict, the Saved session doesn't change and the message says the key works. Running setup again with "Use an existing key" adds no second line.

Until ticket 28, the app ignores `IdentitiesOnly yes` on normal connections and tries every agent key first. The test login must still use only the chosen key.

- [ ] Back-end tests: success with an existing key, a key with a passphrase and a new key; a failure at each step, with the files on the host and this machine checked after it; host already accepts the key; missing `~/.ssh`; `authorized_keys` with no final newline; a refused key removes only this run's line, with other lines unchanged; a config conflict followed by a second run; key name rules and no overwrite; changed host key on the test login. UI tests: lock popover for each login method and Hand-written hosts, both dialog choices, key name errors, passphrase field and checklist outcomes.
