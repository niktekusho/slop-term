# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

The UI is an Electron renderer (React, Chromium) on Windows and macOS. Electron was chosen to ship fast. The user would accept a native OS look on each desktop OS, but this is undecided and is not a platform value here.

## Users

The author, a developer who manages many SSH hosts daily from Windows and macOS. Others may use it later; none do yet. The job is opening shells and browsing remote files across many hosts with little friction.

## Product Purpose

slop-term is an SSH, SFTP and local-shell client in one window. It exists because MobaXterm's free license limits the number of Saved sessions and runs only on Windows. Success means one cross-platform tool with no session limit, whose Saved sessions every other SSH tool can read.

## Positioning

Saved sessions are standard OpenSSH config (`~/.ssh/slop-term.conf`), so `ssh`, `scp` and VS Code Remote-SSH reach the same hosts. The SFTP pane sits in the same window as the terminal and follows its folder. Secrets come from the OS keychain, TPM or KeePass and are never stored by the app. Tabby, Electerm and XPipe each miss at least one of these (spec: Problem Statement).

## Operating Context

One window: Session tree on the left, the active Tab's terminal in the middle, its SFTP pane on the right. There is no Tab strip; open Tabs are listed in the tree under their Saved session. Sessions sync between machines through two files, `slop-term.conf` and `slop-term.json`, using a tool the user already has.

## Capabilities and Constraints

- Saved sessions (SSH and Local shell), folders, Session colours, unlimited count.
- Hand-written hosts from `~/.ssh/config` open read-only and can be moved in.
- Credential providers: OS keychain, TPM (read-only), KeePass files.
- SFTP pane follows the terminal folder via OSC 7 and detects `ssh` typed in local shells.
- One-time MobaXterm import with a preview.
- Planned, not built yet: Key login setup and Key login offer after a password login.
- Terminology follows `GLOSSARY.md`. Full requirements are in `.scratch/slop-term-v1/spec.md`.

## Evidence on Hand

Spec, glossary, design-decision tickets and prototypes under `.scratch/`. No users other than the author, so no testimonials or usage data exist.

## Product Principles

- Standard files over private stores: anything the app writes stays readable by other tools.
- Never hold a secret: read it from a provider at connect time.
- Never edit what the user wrote by hand without an explicit, confirmed action.
- The terminal and the SFTP pane stay in one window.
- Dense and fast for a daily power user.

## Accessibility & Inclusion

- Keyboard-first: every action reachable without a mouse, with visible focus.
- WCAG AA contrast for text and controls, including over Session colours.
