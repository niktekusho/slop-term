# 25 — Saved key passphrase

**What to build:** A key's passphrase is saved once per key file in this machine's keychain. Every Managed Saved session that uses the key can log in with it, and its password reference stays as the fallback.

**Spec:** [Spec: slop-term v1](../../slop-term-v1/spec.md), story 153. Decision: [Key login setup](../../slop-term-v1/issues/30-key-login-setup.md), point 13.

**Blocked by:** None

**Status:** ready-for-agent

- [ ] The app finds a Saved key passphrase from the key file's path. The keychain entry's name is `key-`, the key file name and a short hash of the full path. Nothing about it goes into the Sidecar file or the Managed config.
- [ ] For a locked key, a Managed Saved session with a passphrase reference uses that reference as before. Without one, it uses the Saved key passphrase, whether it has a password reference or none.
- [ ] If the Saved key passphrase is missing, the prompt offers to save it. If it doesn't unlock the key, the prompt says so and offers to update it. Both save only to this machine's keychain, with no KeePass choice. A Hand-written host and a Test get no save offer.
- [ ] The passphrase is saved only after the login works. Saving it leaves the Credential reference as it was.
- [ ] With several locked keys, each one uses its own Saved key passphrase.
- [ ] Transfer connections use the Saved key passphrase and never ask.
- [ ] If the keychain can't be read, the prompt shows the reason. If it can't be written, the Tab shows the reason and stays connected.
- [ ] Deleting a Saved session leaves the Saved key passphrase in the keychain.
- [ ] "Set secret…" still saves a passphrase as a Credential reference, in the keychain or KeePass.
- [ ] Back-end tests: save and reuse on a second Saved session with the same key, password reference kept, update after a wrong passphrase, existing passphrase reference first, two locked keys, same key file name in two folders, no save after a failed login, transfer connection, Saved session delete. UI test: the save and update prompts show no KeePass choice.
