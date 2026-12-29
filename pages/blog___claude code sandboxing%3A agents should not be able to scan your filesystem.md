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
	- I put my whole setup in a repo: [claude-safe](https://gitlab.com/olbotta/claude-safe). The README explains everything, this is the short version
	- on Linux, install what the sandbox needs: `sudo apt-get install bubblewrap socat`
	  logseq.order-list-type:: number
	- if on Ubuntu you MUST follow the writeup. It introduces useful sandboxing with AppArmor: ((6adb2f3b-58f3-4a1d-a93d-ad2f7638da01))
	  logseq.order-list-type:: number
	- in a normal terminal, not inside claude:
	  logseq.order-list-type:: number
		- ```bash
		  git clone https://gitlab.com/olbotta/claude-safe.git
		  cd claude-safe
		  python3 install.py --dry-run   # show what would change
		  python3 install.py
		  ```
	- add the sites you want claude to reach to the `WebFetch` lines in ~/.claude/settings.json. They work for bash commands too
	  logseq.order-list-type:: number
	- never start claude in your home dir: it would become the working directory, and nothing in it would be protected
	  logseq.order-list-type:: number
- ## what do you get?
	- **the sandbox**: claude can't read or change the rest of your home dir, neither with its tools nor with bash
	- **claude-safe**: a cloned repo can bring its own hooks and MCP servers, which run outside the sandbox. This script loads a project's configuration only after I approved it: ((462ea868-65a8-4937-957c-020f6fd772cc))
- ## want more?
	- the sandbox doesn't hide what is inside the project. For extra safety I also use [Cloakroom](https://github.com/shanjeevrajendran/cloakroom), a plugin that hides secrets and personal data before the model sees them. You install it separately: ((0b97efd6-daae-40ae-bec3-f0007bbf97fa))
- ## want to know why this works?
	- this is a writeup written by claude you can use to understand:
	- [[claude code sandboxing writeup]]
- ## want to know why is this not the default?
  collapsed:: true
	- Why people are ok with sharing personal data with anyone (or anything) is beyond my comprehension.