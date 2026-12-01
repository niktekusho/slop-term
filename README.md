# slop-term

SSH, SFTP and local shell client for Windows and macOS.

## Run the app

Close slop-term if it is running, then from the repo root:

```sh
pnpm install
pnpm install-app
```

This builds the app and copies it to your user's apps folder, replacing the previous copy:

- Windows: `%LOCALAPPDATA%\Programs\slop-term\`, with a Start menu shortcut named slop-term.
- macOS: `~/Applications/slop-term.app`, which Spotlight and Launchpad list.

Run `pnpm install-app` again after pulling changes.

To uninstall, delete the folder above. On Windows, also delete `%APPDATA%\Microsoft\Windows\Start Menu\Programs\slop-term.lnk`. Settings and sessions stay in `%APPDATA%\slop-term` or `~/Library/Application Support/slop-term`.

For development, `pnpm start` runs the app from source.

## Set up the commit hook

The pre-commit hook blocks private names in staged text, then runs lint, the type check and the tests related to staged source files. Set it up once per clone, before the first commit. On Windows, run the commands in Git Bash.

1. Run `pnpm install`, then check the current setup from the repo root:

   ```sh
   git config core.hooksPath
   cat "$(git rev-parse --git-path info/private-patterns)"
   ```

   If the first command prints `.githooks` and the second prints your private names, the hook is ready.

2. If the first command prints nothing or another path, turn on the hook:

   ```sh
   git config core.hooksPath .githooks
   ```

3. If the names file is missing or empty, create it. Replace these examples with your own names, such as your work username, computer name and internal domains. This command overwrites the file:

   ```sh
   printf '%s\n' 'my-work-username' 'my-computer-name' 'internal\.example\.com' > "$(git rev-parse --git-path info/private-patterns)"
   ```

   Put one extended regular expression on each line, with no blank lines or comments: a blank line blocks every commit. Upper and lower case match the same. In an editor, save the file as UTF-8 without a BOM. Git doesn't track this file, so keep the names out of the repo.

4. Check that the hook runs: `sh .githooks/pre-commit`

The hook doesn't check text in binary files, commit messages, existing history or a rename with no text changes. `git commit --no-verify` skips it.
