- Once i was using claude code and i noticed it scanned all my FS looking for a specific keyword. I found this behaviour incredibly aggressive: my home dir contains too much personal and sensitive data.
- I wanted agents to access only the working directory and nothing else. This is not trivial to do since they have access to bash commands which can do literally anything.
- Claude Code uses 2 ways to access and modify files
	- builtin tools
	  logseq.order-list-type:: number
	- bash commands
	  logseq.order-list-type:: number
- because of this, simply activating the sandbox is not enough
- #+BEGIN_WARNING
  This is the solution I found, it is not guaranteed to be perfect or to work always. If you have some suggestions you can ((6777caea-0acc-47a0-9c2d-5f7d3ce27104))
  #+END_WARNING
- ## just want the sandbox?
	- put this text in ~/.claude/settings.json (replace `1000` with your user id, `id -u`)
	  logseq.order-list-type:: number
		- ```json
		  {
		    "permissions": {
		      "defaultMode": "auto",
		      "blockReadsOutsideWorkingDirectories": true,
		      "disableBypassPermissionsMode": "disable",
		      "additionalDirectories": ["/tmp/claude-1000"],
		      "ask": [
		        "Edit(.claude/**)",
		        "Bash(git push *)",
		        "WebFetch"
		      ],
		      "deny": [
		        "Edit(.mcp.json)",
		        "Edit(.claude/settings.json)",
		        "Edit(.claude/settings.local.json)",
		        "Edit(.claude/hooks/**)",
		        "Edit(.git/hooks/**)",
		        "Edit(.git/config)",
		        "Edit(~/.claude/settings.json)",
		        "Edit(~/.claude/hooks/**)",
		        "Edit(~/.claude.json)",
		        "Edit(~/.claude/.credentials.json)",
		        "Edit(~/.bashrc)",
		        "Edit(~/.bash_profile)",
		        "Edit(~/.bash_login)",
		        "Edit(~/.profile)",
		        "Edit(~/.zshrc)",
		        "Edit(~/.zshenv)",
		        "Edit(~/.gitconfig)",
		        "Edit(~/.config/git/**)",
		        "Edit(~/.ssh/**)",
		        "Edit(~/.local/bin/**)",
		        "Edit(~/.local/share/applications/**)",
		        "Edit(~/.config/autostart/**)",
		        "Edit(~/.config/environment.d/**)",
		        "Edit(~/.config/systemd/**)"
		      ]
		    },
		    "sandbox": {
		      "enabled": true,
		      "failIfUnavailable": true,
		      "allowUnsandboxedCommands": false,
		      "filesystem": {
		        "denyRead": ["/var/tmp", "/tmp"],
		        "allowRead": ["/tmp/claude-1000"]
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
	- add this hook in ~/.claude/hooks/write-guard.py
	  logseq.order-list-type:: number
	  collapsed:: true
		- ```python
		  #!/usr/bin/env python3
		  """PreToolUse: chiede conferma per le scritture fuori dal progetto."""
		  import json, os, sys
		  from pathlib import Path
		  
		  try:
		      data = json.load(sys.stdin)
		      args = data.get("tool_input") or {}
		      project = Path(os.environ.get("CLAUDE_PROJECT_DIR") or data["cwd"]).resolve()
		      cwd = Path(data.get("cwd") or project)
		      claude_dir = Path.home() / ".claude"
		      allowed = [
		          project,
		          claude_dir / "projects" / str(project).replace("/", "-") / "memory",
		          claude_dir / "plans",
		          Path(f"/tmp/claude-{os.getuid()}"),
		      ]
		      for key in ("file_path", "notebook_path"):
		          p = args.get(key)
		          if isinstance(p, str):
		              target = (cwd / Path(p).expanduser()).resolve()
		              if not any(target == r or r in target.parents for r in allowed):
		                  print(json.dumps({"hookSpecificOutput": {
		                      "hookEventName": "PreToolUse",
		                      "permissionDecision": "ask",
		                      "permissionDecisionReason": f"Scrittura fuori dal progetto: {target}"}}))
		                  break
		  except Exception as e:
		      print(f"write-guard: {e}", file=sys.stderr)
		      sys.exit(2)
		  ```
	- optional: put the instructions in ((9b2e4c1a-7f3d-4e8b-a6c5-1d0f2e3b4a59)) in ~/.claude/CLAUDE.md, so Claude works smoothly inside the sandbox
	  logseq.order-list-type:: number
	- if on Ubuntu you MUST follow the writeup. It introduces useful sandboxing with AppArmor: ((6adb2f3b-58f3-4a1d-a93d-ad2f7638da01))
	  logseq.order-list-type:: number
- ## want to know why this works?
	- this is a writeup written by claude you can use to understand:
	- [[claude code sandboxing writeup]]
- ## want to know why is this not the default?
  collapsed:: true
	- Why people are ok with sharing personal data with anyone (or anything) is beyond my comprehension.