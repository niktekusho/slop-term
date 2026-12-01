# 27 — Key login offer

**What to build:** After a password login on a Managed Saved session, a "Key login?" chip in the Tab's header offers Key login setup without covering the terminal.

**Spec:** [Spec: slop-term v1](../../slop-term-v1/spec.md), stories 148 and 149. Decision: [Key login setup](../../slop-term-v1/issues/30-key-login-setup.md), points 1 to 5. Look: `.scratch/key-login-prototype/index.html`, variant D.

**Blocked by:** 26 — Key login setup

**Status:** ready-for-agent

- [ ] The chip shows on a new Tab after a `password` login, or a `keyboard-interactive` login with exactly one hidden prompt in one round. The password was typed or came from the keychain or KeePass.
- [ ] TPM, key, agent and 2FA logins get no chip. Neither do Hand-written hosts or local shell Tabs running a typed `ssh`.
- [ ] A reconnect neither adds nor removes the chip. Only one Tab per Saved session shows it at a time.
- [ ] The chip's popover has **Set up key login…**, which opens the dialog from ticket 26, **Not now** and **Never for this host**. All three work from the keyboard.
- [ ] "Not now" hides the offer for that Saved session until the app quits and is kept in memory.
- [ ] "Never for this host" is saved in this machine's `settings.json`, keyed by alias, and keeps the other settings. "Set up key login…" stays in the lock popover.
- [ ] After a successful setup, the chip goes away.
- [ ] Back-end tests: each login type that gets or doesn't get the offer, and "Never" after a restart. UI tests: the three choices, "Not now" on a later Tab, one chip with two Tabs open, a reconnect, and keyboard use.
- [ ] Move the prototype to a throwaway branch after this ticket lands.
