# 28 — Follow IdentitiesOnly

**What to build:** When a host sets `IdentitiesOnly yes`, the app offers only its `IdentityFile` keys, as OpenSSH does. Today it ignores the option and tries every agent key first, so the host can end the login before the app reaches the right key.

**Spec:** [Spec: slop-term v1](../../slop-term-v1/spec.md), "Connecting". Decision: [Key login setup](../../slop-term-v1/issues/30-key-login-setup.md), point 10.

**Blocked by:** None

**Status:** ready-for-agent

Needed before relying on Key login setup on a machine with a running agent. It isn't needed on a machine without one.

- [ ] The resolver reads `identitiesonly` from `ssh -G`.
- [ ] With `yes`, the app offers only the `IdentityFile` keys, from their files or from agent keys that match them. No other agent key is offered.
- [ ] An `IdentityFile` key with a passphrase logs in without asking when the agent holds it.
- [ ] Without the option, or with `no`, the login order stays as it is.
- [ ] The rule covers Tabs, the typed-`ssh` pane, Test and transfer connections.
- [ ] Back-end tests with an agent that holds a matching key and others: `yes` offers only the matching key, `yes` with no match falls back to the key file, a locked key held by the agent doesn't ask, and `no` keeps the current order. A transfer connection follows the same rule.
