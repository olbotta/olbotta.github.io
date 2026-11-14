## Requirements
	- Claude Code must not read or modify files outside the project folder, by any means, while still working in auto mode. The project sits inside the home directory, so the home directory has to be blocked except for the project.
	- **Reads**: no files outside the working directory, neither with Claude's tools nor with shell commands.
	- **Writes**: no changes outside the project without your confirmation, and never to files that cause code to run (Claude's configuration, shell, git, SSH, autostart).
	- **Auto mode**: no routine prompts inside the project, but your confirmation for outward actions such as `git push` and web requests.
	- **Working environment**: temporary files, auto memory and Python venvs must keep working.
-
- ## How Claude Code accesses files
	- Claude Code reaches files by three routes, each governed by a different mechanism. That's why no single setting is enough.
	- **Claude's native tools** (Read, Grep, Glob, Edit, Write, ...): governed by permission rules and the read block. They run inside the Claude Code process, so the sandbox doesn't touch them.
	- **Shell commands** (Bash and every process it starts: `cat`, `python`, `git`): governed by the operating system sandbox. Rules on commands only compare the written text.
	- **Processes Claude Code starts** (hooks, MCP servers, plugins, status line): governed by neither. They run with your full permissions, so the files that define them must never be writable by Claude.
	-
- ### The mechanisms
	- **Permission rules.** `deny` beats `ask`, which beats `allow`. An `Edit(...)` rule covers every tool that writes, Write included. Paths use `~` for the home directory and `//` for absolute paths. Project files are written with no prefix, for example `Edit(.claude/**)`, relative to the folder you start Claude from. In the tests, the form with a leading `/` didn't work.
	- **Read rules reach the sandbox.** A `Read(...)` rule under `ask` or `deny` also blocks that path for shell commands, because the sandbox can't stop to ask you.
	- **Read block (`blockReadsOutsideWorkingDirectories`).** Native tools refuse any read outside the working directories. With the sandbox on, shell commands also lose the home directory, except the project and the parts of `~/.claude` that are needed. An `allow` rule doesn't override it: only `additionalDirectories` or `/add-dir` do.
	- **Sandbox.** On Linux it uses bubblewrap. Commands write only to the project and `/tmp/claude-<uid>`, but by default can read almost the whole system, `/tmp` included. Some protected paths always stay unwritable: Claude's settings, hooks, skills and memory, in `~/.claude` and in the project.
	- **Auto mode.** Rules apply first, then reads and edits inside the project go through on their own, and everything else is decided by a classifier model, without asking you. Prompts forced by a hook are still shown.
	- **`PreToolUse` hook.** A script of yours that sees every tool call before it runs and can answer allow, ask or deny.
	- **Settings precedence.** Managed settings win, then `--settings`, then `.claude/settings.local.json`, then `.claude/settings.json`, and finally `~/.claude/settings.json`. Lists such as `deny` are combined.
-
- ## What was done
	- The full `settings.json` and `write-guard.py` are in [[blog/claude code sandboxing: agents should not be able to scan your filesystem]].
	-
- ### Writes
	- **Sandbox with no way out**: `sandbox.enabled`, `failIfUnavailable: true` and `allowUnsandboxedCommands: false`. Claude can't retry a blocked command outside the sandbox, and doesn't start if the sandbox can't. On Ubuntu they are also set in managed settings, so a repository can't override them.
	- **Deny on files that run code**: the project's `.mcp.json`, `.claude/settings*.json` and `.claude/hooks`, git hooks and config, Claude's settings, hooks and credentials, shell startup files, `~/.gitconfig` and `~/.config/git`, `~/.ssh`, `~/.local/bin`, autostart, systemd. A single approved edit to one of them would run code outside the sandbox, so they can't be approved at all.
	- **Ask for the rest of the project's `.claude/`**: skills, agents and CLAUDE.md are only text, so a prompt showing the diff is enough.
	- **`write-guard.py` hook**: Edit and Write outside the project show a prompt, even in auto mode. Only the project's memory folder, `~/.claude/plans` and `/tmp/claude-<uid>` are let through. It resolves symlinks, and blocks the call if it hits an error.
	- **Confirmation for outward actions**: `git push` and WebFetch always ask, where the classifier would allow them.
	- **No bypass mode**: `disableBypassPermissionsMode: "disable"`.
	- Two deliberate choices. No deny on `Edit(~/**)`: the project is inside the home directory, and deny always wins, so it would block the project too. No deny on `~/.claude/**`, so that auto memory keeps working.
	-
- ### Reads
	- `blockReadsOutsideWorkingDirectories: true` stops native tools outside the project and, with the sandbox, hides the home directory from shell commands.
	- `denyRead: ["/var/tmp", "/tmp"]` with `allowRead: ["/tmp/claude-1000"]`: without it, shell commands can read every file in `/tmp`. Only Claude's own folder stays visible (`1000` is your user id, see `id -u`).
	- `additionalDirectories: ["/tmp/claude-1000"]` lets native tools use the session scratchpad too.
	- Never add `~/.claude` as a directory: it makes the transcripts of every session and the credentials readable.
-
- ### Ubuntu prerequisite: AppArmor and a dedicated bwrap
  id:: 6adb2f3b-58f3-4a1d-a93d-ad2f7638da01
	- On Ubuntu 24.04 and later the sandbox may not start. Every Bash command fails before it runs, even `ls .`:
	- ```
	  apply-seccomp: write /proc/self/setgroups (nested userns is capability-restricted; caller must provide CAP_SYS_ADMIN): Permission denied
	  ```
	- The failure is safe, because no command runs outside the sandbox, but it makes Bash unusable. Commands you type with `!` still work, because they run outside the sandbox.
	-
- #### Cause
	- Ubuntu's AppArmor profile `/etc/apparmor.d/bwrap-userns-restrict` runs everything started by `/usr/bin/bwrap` under `unpriv_bwrap`, which strips the `sys_admin` capability the sandbox needs.
	- The profile suggested in the Claude Code docs (`/etc/apparmor.d/bwrap`) uses the same profile name for the same binary. Whichever loads last wins, so it can break after a reboot, and when it wins it removes Ubuntu's protection for every app that uses bwrap (Flatpak, Firefox, Chromium).
	- To confirm, from a normal terminal:
	- ```
	  sudo aa-status | grep -i bwrap
	  sudo journalctl -k | grep -i 'apparmor="DENIED"' | tail -5
	  ```
	- Lines like `bwrap//&unpriv_bwrap` and denials with `profile="unpriv_bwrap" ... capname="sys_admin"` confirm the cause.
	-
- #### Fix: a bwrap copy just for Claude Code
	- Ubuntu's protection stays on for every other program, and only a dedicated copy of bwrap gets an unrestricted profile. Run every step in a normal terminal, not inside Claude.
	- **1. Remove the colliding profile from the docs**, if you created it, and reload Ubuntu's:
		- ```
		  sudo rm -f /etc/apparmor.d/bwrap
		  sudo apparmor_parser -r /etc/apparmor.d/bwrap-userns-restrict
		  ```
	- **2. Copy bwrap to a root-owned folder.** Folder and file must not be writable by your user, or anyone could put another program there and get the profile's permissions.
		- ```
		  sudo install -d -m 0755 -o root -g root /usr/local/lib/claude-bwrap
		  sudo install -m 0755 -o root -g root /usr/bin/bwrap /usr/local/lib/claude-bwrap/bwrap
		  ```
	- **3. Create an AppArmor profile for the copy**, with its own name:
		- ```
		  sudo tee /etc/apparmor.d/claude-bwrap > /dev/null <<'EOF'
		  abi <abi/4.0>,
		  include <tunables/global>
		  
		  profile claude-bwrap /usr/local/lib/claude-bwrap/bwrap flags=(unconfined) {
		    userns,
		    include if exists <local/claude-bwrap>
		  }
		  EOF
		  sudo apparmor_parser -r /etc/apparmor.d/claude-bwrap
		  ```
	- **4. Keep the copy updated** after every apt run, so it gets security updates too:
		- ```
		  echo 'DPkg::Post-Invoke { "install -m 0755 -o root -g root /usr/bin/bwrap /usr/local/lib/claude-bwrap/bwrap || true"; };' \
		    | sudo tee /etc/apt/apt.conf.d/99claude-bwrap
		  ```
	- **5. Point Claude Code at the copy in managed settings.** `sandbox.bwrapPath` is read only from managed settings, because a user-writable file could point it at a fake bwrap. `/etc/claude-code/` is owned by root and overrides every other file. If the file already exists, add the keys instead of overwriting it.
		- ```
		  sudo mkdir -p /etc/claude-code
		  sudo tee /etc/claude-code/managed-settings.json > /dev/null <<'EOF'
		  {
		    "sandbox": {
		      "bwrapPath": "/usr/local/lib/claude-bwrap/bwrap",
		      "enabled": true,
		      "failIfUnavailable": true,
		      "allowUnsandboxedCommands": false
		    }
		  }
		  EOF
		  ```
	-
- #### Verify
	- ```
	  sudo aa-status | grep claude-bwrap        # must appear
	  sudo aa-status | grep -c unpriv_bwrap     # must be > 0: Ubuntu's protection is on
	  ls -l /usr/local/lib/claude-bwrap/bwrap   # root root, -rwxr-xr-x
	  ```
	- Restart Claude Code from the project folder, then:
		- `/status`: `Setting sources` must include the managed settings.
		- Ask Claude to run `echo sandbox-ok`: it must print `sandbox-ok`.
	- If Bash still fails, run `sudo journalctl -k -f | grep DENIED` in another terminal and retry: the line shows which profile blocks it.
	- Don't use `sudo sysctl kernel.apparmor_restrict_unprivileged_userns=0` as a fix: it doesn't survive a reboot and removes the protection for the whole system.
-
- ## CLAUDE.md instructions
  id:: 9b2e4c1a-7f3d-4e8b-a6c5-1d0f2e3b4a59
	- Settings and the sandbox decide what Claude *can* do. `~/.claude/CLAUDE.md` tells Claude how it *should* work, in every project. These are instructions, not rules: when Claude slips, the layers above still hold.
	- **Temporary files** go in the session scratchpad, `/tmp/claude-<uid>/<project>/<session>/scratchpad`. Claude Code announces it in every session, and with the `/tmp` settings above it's the only part of `/tmp` Claude can see.
	- **No `cd`**: a command that changes directory is harder for the permission system to check, and can prompt even in auto mode. Plain commands with paths are easier to check, and to read.
	- **Git**: the sandbox makes `.git/hooks` read-only and shows placeholder entries in the project root, so `git init` and `git add .` fail.
	- ```
	  ## Built-in tools first
	  
	  Use the built-in tools (Read, Edit, Write, and the search tools) for reading,
	  creating and changing files. Use Bash only when no built-in tool can do the job,
	  for example to rename or move files (`mv`), delete files, or run compilers and
	  other programs.
	  
	  - **Change file contents with Edit or Write, not `sed`, `awk`, heredocs or inline
	    scripts.** Every change should be exact and visible as a diff.
	  - **Don't write throwaway scripts to batch edits.** Make the edits one by one
	    with Edit; several independent Edit calls can go in the same response.
	  - **When Bash is unavoidable**, keep the command short and its purpose obvious.
	  
	  ## Shell commands in the sandbox
	  
	  Bash commands run inside a sandbox. Each command is sandboxed separately, and the permission system checks each one before it runs.
	  
	  - **Don't `cd` into subdirectories.** Stay in the project root and pass paths to the commands instead.
	    - Good: `pdftotext docs/file.pdf out/file.txt`, `ls sub/dir`, `python3 script.py data/input.csv`
	    - Avoid: `cd docs && pdftotext file.pdf ../out/file.txt`
	  - **Use relative paths from the project root.** Use absolute paths only when a tool requires them.
	  - **If a tool really needs a different working directory**, use its own option rather than `cd`: `git -C <dir>`, `make -C <dir>`, `tar -C <dir>`, `npm --prefix <dir>`, `curl -o <dir>/<file>`, `unzip -d <dir>`, `find <dir>`. Use `cd` only when there is no alternative, and say why.
	  - **Keep commands simple and readable.** One clear purpose per command, and no long chains of `cd`, `rm` and inline scripts.
	  - **Don't read or write outside the project folder** unless explicitly asked.
	    For temporary files, use the session scratchpad under `/tmp/claude-1000/`
	    and clean it up at the end.
	  
	  ## Git in the sandbox
	  
	  - **`git init` fails inside the sandbox** (`.git/hooks` is read-only). Ask the user to run `! git init` in the prompt; after that, add, commit, log and history rewrites work normally.
	  - **The sandbox shows placeholder entries in the project root** (`.bashrc`, `.gitconfig`, `.vscode`, `.idea`, ... as character devices). They don't really exist: ignore them in `git status`, and never use `git add -A` or `git add .`, which fail on them. Stage explicit paths instead.
	  ```
	-
- ### Limits
	- Git fails in shell commands when `.git` points outside the project (for example Logseq's git folder or a worktree): the sandbox hides the real repository.
	- Claude Code itself still writes some files to the session folder in `/tmp`, such as long command outputs. No instruction changes that.
	-
- ### Check
	- Start a new session and ask Claude to run `ls /tmp`: it should show only `claude-<uid>`.
	- Ask Claude to convert a PDF in a subfolder: the command should name the path (`pdftotext docs/file.pdf ...`) instead of starting with `cd`.
-
- ## Sources
	- [Settings files and precedence](https://code.claude.com/docs/en/settings)
	- [All settings](https://code.claude.com/docs/en/settings-reference)
	- [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing)
	- [Choose a permission mode](https://code.claude.com/docs/en/permission-modes)
