# 29 — SSH agent help

**What to build:** The Key login setup dialog explains how to let the SSH agent hold a key with a passphrase, for machines where the user can turn the agent on.

**Spec:** [Spec: slop-term v1](../../slop-term-v1/spec.md), story 154. Decision: [Key login setup](../../slop-term-v1/issues/30-key-login-setup.md), point 14.

**Blocked by:** 26 — Key login setup

**Status:** ready-for-agent

**Priority:** low. The user's work laptop can't use the agent, because enabling the Windows service needs admin rights.

- [ ] "Use the SSH agent instead" next to the passphrase field opens the steps inside the dialog. Each command has a Copy button and uses the selected key's real path, quoted for the shell. The app runs none of the commands and passes no passphrase to the agent.
- [ ] Windows, when the app can't reach the default agent: run `Set-Service ssh-agent -StartupType Automatic; Start-Service ssh-agent` once in PowerShell as administrator. The text says to ask the IT team without admin rights. This step is hidden when the default agent responds.
- [ ] Windows, to add the key: run `ssh-add "<path>"` in a normal PowerShell window under the user's own account.
- [ ] When `SSH_AUTH_SOCK` is set on Windows and that agent doesn't respond, the text says to start that agent and shows no service command.
- [ ] macOS and Linux show `ssh-add <path>` and say that the key may need adding again after a logout or restart. With no agent, the text says to start one and make sure slop-term gets its `SSH_AUTH_SOCK`, which may mean restarting slop-term.
- [ ] The text says that the agent can offer the key to any host without `IdentitiesOnly yes`, and shows `ssh-add -d "<path>"` to remove it. On Windows it also says that the agent keeps the key after a restart. The `IdentitiesOnly` text is true only once ticket 28 ships, so until then it says that slop-term offers agent keys to every host.
- [ ] "Check again" refreshes the agent state and key list, and keeps the dialog open with its choices. When the agent holds the selected key, the passphrase field goes away.
- [ ] Back-end tests: agent unreachable, empty, and holding the key. UI tests: the steps for each platform and agent state, the copied commands with a space in the path, and "Check again" keeping the choices.
