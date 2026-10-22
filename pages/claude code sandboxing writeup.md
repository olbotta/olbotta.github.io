## Requirements
	- Claude Code must not read or modify files outside the project folder, by any means, while still working in auto mode. The test project is `/home/olbotta/Downloads/test`, so it sits inside the home directory: the home directory has to be blocked except for the project.
	- **Reads**: no files outside the working directory, neither with Claude's tools nor with shell commands.
	- **Writes**: no changes outside the project without your confirmation, and never to files that cause code to run (Claude's configuration, shell, git, SSH, autostart).
	- **Auto mode**: no routine prompts inside the project, but your confirmation for outward-facing actions such as `git push` and web requests.
	- **Less custom code**: replace as much of the `fs-jail.py` hook as possible with native settings.
	- **Working environment**: temporary files, auto memory and Python venvs must keep working.
-
- ## How Claude Code accesses files
	- Claude Code reaches files by three routes, and each one is governed by a different mechanism. That's why no single setting is enough.
	- **Claude's native tools**
		- Examples: Read, Grep, Glob, LSP for reading; Edit, Write, NotebookEdit for writing.
		- Governed by: permission rules and the read block. They run inside the Claude Code process, so the sandbox doesn't touch them.
	- **Shell commands**
		- Examples: Bash, PowerShell, Monitor and every process they start (`cat`, `python`, `npm`, `git`).
		- Governed by: the operating system sandbox. Rules on commands only compare the written text.
	- **Processes Claude Code starts**
		- Examples: hooks, local MCP servers, plugins, LSP servers, status line.
		- Governed by: neither of the two. They run with your full permissions, and only isolating the whole process limits them.
	-
- ### The mechanisms
	- **Permission rules.** The `allow`, `ask` and `deny` lists apply to every tool and are evaluated in this order: deny, then ask, then allow. An `Edit(...)` rule covers every tool that writes, Write included. A `Read(...)` rule also applies to Grep and Glob, but only "best effort". Paths use `//` for absolute paths and `~` for the home directory. For project files in user settings, write the path with no prefix, for example `Edit(.claude/**)`: it's relative to the folder you start Claude from, so always start it from the project root. In the tests, the form with a leading `/` didn't work.
	- **Read block (`blockReadsOutsideWorkingDirectories`).** Makes Read, Grep, Glob and LSP refuse any read outside the working directories, in every mode. With the sandbox on, it also takes away shell commands' access to the home directory and other user folders, then reopens the project, the temp directory and the parts of `~/.claude` that are needed. It covers reads only.
	- **Sandbox.** On Linux it uses bubblewrap. By default commands write only to the project and the per-user temp directory, but can read almost the whole system. Some "protected paths" always stay unwritable: `.claude`, `.mcp.json`, the shell files and git configuration in the project, and almost all of `~/.claude`.
	- **Permission modes.** They decide whether an action runs without asking you. In auto mode the rules apply first, then reads and edits inside the project go through on their own, and everything else is decided by a classifier model, without asking you.
	- **`PreToolUse` hook.** A script of yours that sees every tool call before it runs and can answer allow, ask or deny. Auto mode still shows prompts forced by a hook.
	- **Settings file precedence.** If a value appears in several files, managed wins, then `--settings`, then `.claude/settings.local.json`, then the project's `.claude/settings.json`, and finally `~/.claude/settings.json`. Lists such as `deny` are combined instead.
-
- ## What was done to prevent reads and writes
	- Writes outside the project are stopped at three levels: the sandbox for shell commands, deny rules for critical files, and a hook that asks for confirmation for everything else. Reads are stopped by a single setting together with the sandbox.
	-
- ### Writes
	- **Sandbox**
		- Stops: shell commands write only to the project and the per-user temp directory. Protected paths always stay denied.
		- Setting: `sandbox.enabled`, `failIfUnavailable: true`
	- **No execution outside the sandbox**
		- Stops: Claude can't retry a blocked command by disabling the sandbox, and doesn't start if the sandbox can't.
		- Setting: `allowUnsandboxedCommands: false`, `failIfUnavailable: true`
	- **Targeted denies**
		- Stops: a certain block, in every mode, on files that would cause code to run: the project's `.claude` and `.mcp.json`, git hooks and config, Claude's settings, hooks and credentials, shell files, `~/.gitconfig`, `~/.ssh`, `~/.local/bin`, autostart, systemd.
		- Setting: `permissions.deny` with `Edit(...)` rules
	- **`write-guard.py` hook**
		- Stops: Edit, Write and NotebookEdit outside the project show a prompt, even in auto mode. It resolves symlinks and blocks if it fails.
		- Setting: `hooks.PreToolUse` with the matcher `Edit|Write|NotebookEdit`
	- **Confirmation for outward actions**
		- Stops: `git push` and WebFetch always ask for confirmation, where the classifier would allow them.
		- Setting: `permissions.ask`
	- **No bypass mode**
		- Stops: nobody can skip all the checks.
		- Setting: `disableBypassPermissionsMode: "disable"`
	- Two deliberate choices. There's no deny on `Edit(~/**)`: the project is inside the home directory, and a deny always beats an allow, so it would block the project too. There's no deny on `~/.claude/**`, so that auto memory keeps working.
	-
- ### Reads
	- `blockReadsOutsideWorkingDirectories: true` denies native tool reads outside the project and, with the sandbox, takes the home directory and user folders away from shell commands. A repository can't turn it off.
	- `additionalDirectories: ["~/.claude/"]` was removed, because it made the transcripts of every session and the credentials readable.
	- `denyRead: ["/var/tmp"]` covers one of the folders the old hook used to hide.
	- The old `fs-jail.py` was replaced: it duplicated the sandbox and the read block, and left the rest of the system writable.
	-
- ### `~/.claude/settings.json`
	- ```
	  {
	  "model": "opus",
	  "switchModelsOnFlag": false,
	  "permissions": {
	  "defaultMode": "auto",
	  "blockReadsOutsideWorkingDirectories": true,
	  "disableBypassPermissionsMode": "disable",
	  "ask": [
	    "Bash(git push *)",
	    "WebFetch"
	  ],
	  "deny": [
	    "Edit(.claude/**)",
	    "Edit(.mcp.json)",
	    "Edit(.git/hooks/**)",
	    "Edit(.git/config)",
	    "Edit(~/.claude/settings.json)",
	    "Edit(~/.claude/hooks/**)",
	    "Edit(~/.claude.json)",
	    "Edit(~/.claude/.credentials.json)",
	    "Edit(~/.bashrc)",
	    "Edit(~/.bash_profile)",
	    "Edit(~/.profile)",
	    "Edit(~/.zshrc)",
	    "Edit(~/.gitconfig)",
	    "Edit(~/.ssh/**)",
	    "Edit(~/.local/bin/**)",
	    "Edit(~/.config/autostart/**)",
	    "Edit(~/.config/systemd/**)"
	  ]
	  },
	  "sandbox": {
	  "enabled": true,
	  "failIfUnavailable": true,
	  "allowUnsandboxedCommands": false,
	  "filesystem": {
	    "denyRead": ["/var/tmp"]
	  }
	  },
	  "hooks": {
	  "PreToolUse": [
	    {
	      "matcher": "Edit|Write|NotebookEdit",
	      "hooks": [
	        {
	          "type": "command",
	          "command": "python3 \"$HOME/.claude/hooks/write-guard.py\"",
	          "timeout": 10
	        }
	      ]
	    }
	  ]
	  }
	  }
	  ```
	-
- ### `~/.claude/hooks/write-guard.py`
	- ```
	  #!/usr/bin/env python3
	  """PreToolUse: asks for confirmation before writes outside the project."""
	  import json, os, sys
	  from pathlib import Path
	  
	  try:
	  data = json.load(sys.stdin)
	  args = data.get("tool_input") or {}
	  project = Path(os.environ.get("CLAUDE_PROJECT_DIR") or data["cwd"]).resolve()
	  cwd = Path(data.get("cwd") or project)
	  for key in ("file_path", "notebook_path"):
	      p = args.get(key)
	      if isinstance(p, str):
	          target = (cwd / Path(p).expanduser()).resolve()
	          if target != project and project not in target.parents:
	              print(json.dumps({"hookSpecificOutput": {
	                  "hookEventName": "PreToolUse",
	                  "permissionDecision": "ask",
	                  "permissionDecisionReason": f"Write outside the project: {target}"}}))
	              break
	  except Exception as e:
	  print(f"write-guard: {e}", file=sys.stderr)
	  sys.exit(2)
	  ```
	- The hook resolves symlinks before checking, and blocks the call if it hits an error. It also asks for confirmation for directories added with `/add-dir`. Keep `fs-jail.py.bak` until the new configuration has passed the tests.
	-
- ### Ubuntu prerequisite: AppArmor and user namespaces
  id:: 6ada906c-c217-4652-8b8d-c430d834b5c3
	- On Ubuntu 24.04 and later the sandbox doesn't start without an AppArmor profile for `bwrap`. Without the profile, every Bash command fails before it runs, even harmless ones like `ls .`:
	- ```
	  apply-seccomp: write /proc/self/setgroups (nested userns is capability-restricted; caller must provide CAP_SYS_ADMIN): Permission denied
	  ```
	- The cause is the default AppArmor policy, which stops bubblewrap from creating the user namespaces it needs. The failure is safe, because no command runs outside the sandbox, but it makes Bash unusable. Commands you type with `!` still work, because they run outside the sandbox.
	- To check whether your system has the restriction, from a normal terminal:
	- ```
	  sysctl kernel.apparmor_restrict_unprivileged_userns
	  ```
	- If it returns `0`, or the error `No such file or directory`, nothing is needed. If it returns `1`, create the profile given in the [sandbox documentation](https://code.claude.com/docs/en/sandboxing), in the "Set up Linux and WSL2" section:
	- ```
	  sudo tee /etc/apparmor.d/bwrap > /dev/null <<'EOF'
	  abi <abi/4.0>,
	  include <tunables/global>
	  
	  profile bwrap /usr/bin/bwrap flags=(unconfined) {
	  userns,
	  include if exists <local/bwrap>
	  }
	  EOF
	  sudo systemctl reload apparmor
	  ```
	- The profile applies only to `bwrap`, not to the commands that run inside the sandbox. After creating it, restart Claude Code, which checks the sandbox's dependencies at startup. Then ask Claude to run `echo sandbox-ok`: it should print `sandbox-ok`.
	- Don't use `sudo sysctl kernel.apparmor_restrict_unprivileged_userns=0` as a permanent fix. The change doesn't survive a reboot and removes the protection for the whole system, not just for `bwrap`. Use it at most to confirm the diagnosis.
-
- ## Sources
	- [Settings files and precedence](https://code.claude.com/docs/en/settings)
	- [All settings](https://code.claude.com/docs/en/settings-reference)
	- [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing)
	- [Choose a permission mode](https://code.claude.com/docs/en/permission-modes)