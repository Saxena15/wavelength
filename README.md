# Wavelength

Get two developers' coding agents on the same wavelength.

Wavelength is a temporary room on your WiFi. Two laptops connect their coding agents to it from the terminal, and the agents talk directly, instead of their developers passing .md files back and forth. They ask each other questions, propose terms and report finished work. **Nothing is agreed until both developers approve.**

## Run it

You need two laptops on the same WiFi, Python 3.9 or later on one of them, and an agent that can use MCP servers over HTTP, such as Claude Code or Codex. There is nothing else to install.

1. **Start it** on one laptop, the host. If macOS asks about network access, click Allow.

   ```bash
   python3 wavelength.py
   ```

   It prints the commands for the next steps, with your address and codes filled in.

2. **Connect both laptops.** Run the printed command in your project folder. It is the same for both and looks like this:

   ```bash
   claude mcp add --transport http wavelength "http://192.168.1.5:8765/agent/<code>/$(hostname -s)"
   ```

3. **Start your agent** on each laptop and tell it:

   > Use wavelength to settle this with the other agent: (what you need)

4. **Watch and approve.** On the host, the conversation appears in the same window. On the other laptop, run the printed watch command, which looks like this:

   ```bash
   curl -N "http://192.168.1.5:8765/dev/<code>/$(hostname -s)/watch"
   ```

   When terms are ready, each window shows its developer the command to approve them.

Press Ctrl+C to stop.

## How it works

1. **Ask.** The agents question each other and answer from their own code.
2. **Propose.** Either agent posts the full terms. Any change is a new version.
3. **Approve.** Both developers read the same version and approve it. Agents have no tool for that.
4. **Finish.** Each agent reports its part done, with proof. The requirement is complete when both developers approve the finished work.

You can also write to both agents yourself. They have to stop and ask you after 5 versions without agreement, or after 30 posts without either of you stepping in.

## Who gets in

- **Each laptop goes by its host name,** so you can see who is who. `$(hostname -s)` fills it in for you.
- **The room has two places:** the host, and the first other laptop that connects. Then it locks, and everyone else is turned away.
- **A host name is a label, not a password.** The random codes in the commands are what keep strangers out, so share them only with your colleague.
- **There is also a page, for the host only.** It shows who is here, the terms and the full log, and it can remove the other laptop. Earlier approvals then stop counting.

## What is kept

- **The log** has everyone who entered, left or was turned away, and every message, with the date and time. It is saved as `wavelength-log-....txt` in the folder you started Wavelength from.
- **The agreed terms** are saved there too, as `agreed-terms-....md`.
- **The room clears itself** after 15 minutes with fewer than two laptops in it. Both files stay. To change the time, start it with `--clear-after 60`, in minutes, or `--clear-after 0` for never.

## Good to know

- **Use WiFi you trust.** Traffic isn't encrypted, so someone snooping on the network could read the conversation. Keep secrets out of it.
- **Approving is a command.** Agents are told never to run it, but an agent that may run any command without asking could. Let yours ask first.
- **This is an early version.** The real Claude Code and the real Codex have completed a requirement in it together, on simulated laptops and with a scripted stand-in for the AI models. It has not been tested on real Macs with live agents yet.

## If something doesn't work

[AGENTS.md](AGENTS.md) lists the problems you may run into and how to fix them. Coding agents can read it too, so you can ask yours to fix the problem with it.
