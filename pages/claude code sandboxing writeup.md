## Requirements
	- Claude Code must not read or modify files outside the project folder, by any means, while still working in auto mode. The project sits inside the home directory, so the home directory has to be blocked except for the project.
	- **Reads**: no files outside the working directory, neither with Claude's tools nor with shell commands.
	- **Writes**: no changes outside the project unless you open a folder yourself, and never to files that cause code to run (Claude's configuration, shell, git, SSH, autostart).
	- **Auto mode**: no routine prompts inside the project, but your confirmation for `git push`, and a list of known sites for web access.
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
	- **Read block (`blockReadsOutsideWorkingDirectories`).** Native tools refuse any read outside the working directories. With the sandbox on, shell commands also lose the home directory, except the project and the parts of `~/.claude` that are needed. An `allow` rule doesn't override it: only `additionalDirectories` or `/add-dir` do. For shell commands alone, `sandbox.filesystem.allowRead` reopens single paths.
	- **Write block (`blockWritesOutsideWorkingDirectories`).** Edit, Write and NotebookEdit refuse any path outside the working directories. A few of Claude Code's own files stay writable: plans, the session scratchpad and the `.md` files in the project's auto memory. It doesn't cover shell commands, which the sandbox already limits. Needs Claude Code 2.1.314 or later.
	- **Sandbox.** On Linux it uses bubblewrap. Commands write only to the project and `/tmp/claude-<uid>`, but by default can read almost the whole system, `/tmp` included. Some protected paths always stay unwritable: Claude's settings, hooks, skills and memory, in `~/.claude` and in the project.
	- **Auto mode.** Rules apply first, then reads and edits inside the project go through on their own, and everything else is decided by a classifier model, without asking you. Prompts forced by a hook are still shown.
	- **`PreToolUse` hook.** A script that sees every tool call before it runs and can answer allow, ask or deny. This setup no longer needs one of its own, but Cloakroom (below) works through hooks.
	- **Settings precedence.** Managed settings win, then `--settings`, then `.claude/settings.local.json`, then `.claude/settings.json`, and finally `~/.claude/settings.json`. Lists such as `deny` are combined.
-
- ## What was done
	- The full settings are in [sandbox-settings.json](https://gitlab.com/olbotta/claude-safe/-/blob/main/sandbox-settings.json), and the installer adds them for you: see ((462ea868-65a8-4937-957c-020f6fd772cc)).
	-
- ### Writes
	- **Sandbox with no way out**: `sandbox.enabled`, `failIfUnavailable: true` and `allowUnsandboxedCommands: false`. Claude can't retry a blocked command outside the sandbox, and doesn't start if the sandbox can't. On Ubuntu they are also set in managed settings, so a repository can't override them.
	- **Write block**: `blockWritesOutsideWorkingDirectories: true`. Everything outside the project is refused, not just a list of known dangerous files.
		- It replaces two things from the first version of this setup: the long list of `deny` rules on files in the home directory, and the `write-guard.py` hook that asked for confirmation. If you used the hook, remove it from `settings.json` first and delete the file after: a hook whose script is missing blocks every edit.
		- To work on a folder outside the project, open it for the session with `/add-dir <folder>`. An `allow` rule isn't enough.
		- It also removes Claude's `EnterWorktree` and `ExitWorktree` tools. Start in a worktree with `claude --worktree <name>` instead.
	- **Deny on the project files that run code**: `.mcp.json`, `.claude/settings*.json`, `.claude/hooks`, git hooks and git config. They are inside the project, so the write block doesn't cover them. Claude Code applies the same rules to shell commands.
	- **Ask for the rest of the project's `.claude/`**: skills, agents and CLAUDE.md are only text, so a prompt showing the diff is enough. The same goes for `~/.claude/rules`, if you open it with `/add-dir`.
	- **Confirmation for `git push`**, where the classifier could allow it.
	- **No bypass mode**: `disableBypassPermissionsMode: "disable"`.
	- **Never start Claude in the home directory**: it would become the working directory, and neither block would protect it.
	-
- ### Reads
	- `blockReadsOutsideWorkingDirectories: true` stops native tools outside the project and, with the sandbox, hides the home directory from shell commands.
	- `denyRead: ["/var/tmp"]`: the read block covers the home directory and the usual mount points, not `/var/tmp`.
	- **Don't add `/tmp` to `denyRead`**, as the first version of this setup did. Claude Code keeps the sockets of its network proxy there, and hiding them breaks every connection, allowed sites included (`Proxy CONNECT aborted`, curl exit code 56). The price is that shell commands can read what other programs leave in `/tmp`.
	- `Read(.env)` under `deny` hides `.env` files inside the project, in subfolders too. A `Read` deny also stops Edit and Write on the same file.
	- `allowRead` reopens single paths in the home directory for shell commands, for example `~/.local/bin/uv` and `~/.local/share/uv/python` if you use uv (with `~/.cache/uv` in `allowWrite`). Don't list folders that contain tokens: any command could read them.
	- `additionalDirectories: ["/tmp/claude-1000"]` lets native tools use the session scratchpad too.
	- Never add `~/.claude` as a directory: it makes the transcripts of every session and the credentials readable.
-
- ### Web access
	- There is one list of sites, the `WebFetch(domain:...)` rules under `allow` in `~/.claude/settings.json`. They cover both the WebFetch tool and shell commands, in every project. `example.com` doesn't include its subdomains: add `*.example.com` for those.
	- For a site that isn't listed, auto mode doesn't always ask you. Claude can name the site together with the command, and the classifier decides for that command only. Otherwise the connection is refused.
	- **"Yes, and don't ask again" isn't enough for shell commands.** It saves the site in the project's `.claude/settings.local.json`, which counts for WebFetch. With `enabled: true` and `allowUnsandboxedCommands: false` in managed settings, Claude Code ignores the sites a project allows for sandboxed commands, often without saying so. That is what keeps a cloned repository from opening its own network access, so add the site to your user settings instead.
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
	- Settings and the sandbox decide what Claude *can* do. `~/.claude/CLAUDE.md`, or a file in `~/.claude/rules/`, tells Claude how it *should* work, in every project. These are instructions, not rules: when Claude slips, the layers above still hold.
	- **Temporary files** go in the session scratchpad, `/tmp/claude-<uid>/<project>/<session>/scratchpad`. Claude Code announces it in every session, and with the settings above `/tmp/claude-<uid>` is the only part of `/tmp` its native tools can use.
	- **No `cd`**: a command that changes directory is harder for the permission system to check, and can prompt even in auto mode. Plain commands with paths are easier to check, and to read.
	- **Git**: the sandbox makes `.git/hooks` read-only and shows placeholder entries in the project root, so `git init` and `git add .` fail.
	- ```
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
	  
	  ## Network allow-list
	  
	  When a project needs a site that isn't reachable yet (a package registry, an API, a
	  documentation site), and only then, propose adding it:
	  
	  - Name each host and why the project needs it. Prefer exact hosts to wildcards, and
	    the fewest hosts that do the job.
	  - The list is the `WebFetch(domain:<host>)` rules in `permissions.allow` of
	    `~/.claude/settings.json`. I edit that file myself: give me the line to add, and
	    remind me that it applies to every project.
	  - Don't use a project's `.claude/settings.json` for this: Claude Code ignores its
	    domains for sandboxed commands.
	  ```
	-
- ### Limits
	- Git fails in shell commands when `.git` points outside the project (for example Logseq's git folder): the sandbox hides the real repository. Worktrees made by Claude Code are an exception, it keeps their repository reachable.
	- **A write to the home directory can look successful and be lost.** Shell commands see a temporary, empty home: `touch ~/file` gives no error, but the file is gone when the command ends. Programs that install into `~/.local` or save to `~/.config` have to be run by you.
	- Hooks, plugins, MCP servers and the commands in `excludedCommands` run outside the sandbox.
	- Claude Code itself still writes some files to the session folder in `/tmp`, such as long command outputs. No instruction changes that.
	-
- ### Check
	- Start a new session and ask Claude to create `~/block-test.txt` with the Write tool: it must be refused, naming `blockWritesOutsideWorkingDirectories`.
	- Ask it to read `~/.profile` with the Read tool: it must be refused too.
	- Ask it to run `ls ~/.ssh`: it must show nothing or fail.
	- Ask it to run `curl https://example.com`: it must be blocked, unless Claude names the site and the classifier accepts it. A site on your list must answer.
	- Ask Claude to convert a PDF in a subfolder: the command should name the path (`pdftotext docs/file.pdf ...`) instead of starting with `cd`.
-
- ## claude-safe: approve a project's configuration first
  id:: 462ea868-65a8-4937-957c-020f6fd772cc
	- **The gap it closes.** A repository can ship its own Claude Code configuration: hooks, MCP servers, settings, skills, `CLAUDE.md`. Hooks and MCP servers run outside the sandbox with your full permissions, so a cloned project could run code just because you opened it and accepted the trust prompt.
	- **What it does.** [claude-safe](https://gitlab.com/olbotta/claude-safe) is a small Python script that starts Claude Code in your place. Until you approve the project's configuration, it runs `claude --setting-sources user`, which loads only your own settings. Once approved, the project opens normally until one of those files changes.
	- **How it notices changes.** It keeps a SHA-256 hash of every `.claude/` folder, `.mcp.json`, `CLAUDE.md` and `CLAUDE.local.md`, in the project, its subfolders and the folders above it up to the home directory.
	- **Claude can't approve for you.** Approvals are saved in `~/.claude/claude-safe/`, which the write block and the sandbox keep out of its reach. Without the write block, add `Edit(~/.claude/claude-safe/**)` under `deny`.
	-
- ### Install
	- The code is on [GitLab](https://gitlab.com/olbotta/claude-safe). Its README is a complete guide to this whole setup, and its installer adds the sandbox settings too. It shows the changes to `settings.json` and asks before applying them.
	- It needs Python 3.9 or later. Run this in a normal terminal, not inside Claude Code:
	- ```bash
	  git clone https://gitlab.com/olbotta/claude-safe.git
	  cd claude-safe
	  python3 install.py --dry-run   # show what would change
	  python3 install.py
	  ```
	- The installer copies the files instead of linking them, so that the installed copy is where Claude can't change it. It also offers to add `alias claude='claude-safe run'` to your shell.
	-
- ### Use
	- Start `claude` as usual. If the configuration is new or has changed, a message says that it wasn't loaded.
	  logseq.order-list-type:: number
	- `/inspect-project` has Claude examine it and list what would run on its own. Check those commands yourself too.
	  logseq.order-list-type:: number
	- `! claude-safe approve` approves it as it is now.
	  logseq.order-list-type:: number
	- `/exit` closes the session and reopens the same conversation with the full configuration.
	  logseq.order-list-type:: number
	- `claude-safe status` lists the files that are new (`+`), changed (`~`), removed (`-`) or unchanged (`=`), and `claude-safe revoke` removes the approval.
	- **In a background session, approve from a terminal instead.** Pressing `←` on an empty prompt opens the agents view and moves the conversation to the background. When you go back into it, `/exit` only detaches, and commands typed with `!` run *inside* the sandbox, without any notice. There `claude-safe` isn't visible, and anything saved in the home directory is lost.
		- I tested it with Claude Code 2.1.358 on Linux: the same `!` command ran outside the sandbox in the foreground and inside it after `←`. The docs only say that `!` runs outside "in most sessions".
		- To see where you are, type `! echo "${SANDBOX_RUNTIME:-outside}"`: it prints `1` inside the sandbox.
		- To approve, stop the session with `/stop`, leave the agents view, run `claude-safe approve` in the project folder, then `claude --resume`.
		- Don't add `claude-safe` to `excludedCommands` to get around this: Claude could then approve a project by itself.
	-
- ### Limits
	- Until you approve, **all** the project's settings are skipped, including the restrictive ones. If a project turns a plugin off, that plugin is on again.
	- Your own changes count too: a permission saved with "don't ask again", or a folder saved with `/add-dir`, ends up in `.claude/settings.local.json` and needs a new approval. Run `claude-safe status` before approving, to see exactly what you are accepting.
	- It checks when Claude Code starts, not during a session. Restart after a `git pull`.
	- It doesn't notice changes to files outside the configuration: scripts elsewhere in the project, downloaded packages, files imported with `@` in `CLAUDE.md`.
	- It works only through the alias, not in the VS Code extension, the desktop app or scripts that call `claude`.
	-
- ## Cloakroom: hide secrets and personal data from the model
  id:: 0b97efd6-daae-40ae-bec3-f0007bbf97fa
	- The sandbox decides which files Claude can reach. It does nothing about what is *inside* the project: whatever Claude reads there is sent to the model.
	- [Cloakroom](https://github.com/shanjeevrajendran/cloakroom) is a free, open source plugin (Apache-2.0) for that part. Through hooks, it checks what comes back from file reads, commands and MCP servers, and swaps keys, passwords and personal data for placeholders such as `PII_SECRET_1` before the model sees them. When Claude writes a file or runs a command with a placeholder, the real value is put back on your machine.
	- Detection uses pattern rules and a small local model. According to its README, nothing leaves the machine except the one-time model download, and the values are kept in an encrypted vault.
	- To install it, run these inside Claude Code one at a time, then restart:
	- ```
	  /plugin marketplace add shanjeevrajendran/cloakroom
	  /plugin install cloakroom@cloakroom
	  ```
	- To check it, run `cloakroom doctor` in a terminal: every line should say ok.
	-
- ### Limits
	- It isn't a sandbox, and its README says so: it complements the setup above, it doesn't replace it.
	- Names, emails and addresses that you type in the prompt go through. Only high-risk secrets, cards and social security numbers are stopped, once.
	- It masks some harmless text too, and checking large outputs takes time because the model runs on your computer.
	- It is a plugin, so it runs outside the sandbox with your permissions: install it only if you trust it.
-
- ## Sources
	- [claude-safe](https://gitlab.com/olbotta/claude-safe)
	- [Settings files and precedence](https://code.claude.com/docs/en/settings)
	- [All settings](https://code.claude.com/docs/en/settings-reference)
	- [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing)
	- [Choose a permission mode](https://code.claude.com/docs/en/permission-modes)
	- [Bash sandboxing reference](https://code.claude.com/docs/en/sandbox-reference)
	- [Enforce sandboxing with managed settings](https://code.claude.com/docs/en/sandbox-admin-config)
	- [Agent view and background sessions](https://code.claude.com/docs/en/agent-view)
	- [Cloakroom](https://github.com/shanjeevrajendran/cloakroom)
