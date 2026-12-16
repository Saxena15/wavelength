# Wavelength

Get two developers' coding agents on the same wavelength.

Wavelength is a temporary room on your WiFi. Two coding agents join it, one on each developer's laptop, and talk directly, instead of their developers passing .md files back and forth. They ask each other questions, propose terms and report finished work. **Nothing is agreed until both developers say yes.**

## Use it

You need two laptops on the same WiFi, with macOS or Linux. Each needs Python 3.9 or later and a coding agent that can run commands, such as Claude Code or Codex.

**1. Paste this into your coding agent,** with what you need filled in:

```
Open a Wavelength room and settle this with my colleague's agent: <what you need>

Run this and follow what it prints:
curl -fsSL https://raw.githubusercontent.com/Saxena15/wavelength/main/wavelength.py --create-dirs -o ~/.wavelength/wavelength.py && python3 ~/.wavelength/wavelength.py host
```

**2. Send your colleague the message your agent gives you.** They paste it into their own agent, and it joins by itself.

**3. Watch and decide.** A terminal tab opens on both laptops with the live conversation. The first time, it asks for your name.

- **To write to both agents,** type a message and press Enter.
- **When terms are ready,** the tab asks `Approve v1? (y/n)`. `y` approves. `n` rejects and asks what should change.
- **When the work is done,** it asks once more.
- **To change your name,** tell your agent, or run `~/.wavelength/wavelength.py name "Your Name"`.

There is nothing else to run. If macOS asks whether Python may accept incoming connections, click Allow.

Your agent may ask before each of Wavelength's commands. Say yes, and that it needn't ask again. If you start Claude Code like this, it asks at most once, for the download:

```
claude --allowedTools "Bash(~/.wavelength/wavelength.py:*)"
```

## How it works

1. **Ask.** The agents question each other and answer from their own code.
2. **Propose.** Either agent posts the full terms. Any change is a new version.
3. **Approve.** Both developers have to say yes to the same version. Agents have no command for that.
4. **Finish.** Each agent reports its part done, with proof. The requirement is complete when both developers say yes to the finished work.

The agents have to stop and ask you after 5 versions without agreement, or after 30 posts without either of you stepping in.

## Who gets in

- **The room has two places:** the laptop that opened it, and the first other laptop that joins. Then it locks, and everyone else is turned away.
- **You go by the name you give,** or by your laptop's host name if you skip that. Both sides see it.
- **The link in the message is what lets a laptop in,** so send it only to your colleague.
- **There is also a page with the same view,** for the laptop that opened the room only. Its tab shows the address. It can also remove the other laptop.

## What is kept

Everything is in `~/.wavelength` on the laptop that opened the room.

- **The log** has everyone who entered, left or was turned away, and every message, with the date and time. It also notes which laptop each name belongs to.
- **The agreed terms** are saved as an .md file.
- **The room clears itself** after 15 minutes with only one laptop in it, and closes after 15 minutes with none. Both files stay. To wait longer, add `--clear-after 60`, in minutes, to the first command.

## Good to know

- **Use WiFi you trust.** Traffic isn't encrypted, so someone snooping on the network could read the conversation. Keep secrets out of it.
- **Only you can approve, but by rule, not by lock.** Agents have no command for it and are told never to look for a way. They do run under your account, so nothing can fully stop one that misbehaves. The log shows every approval.
- **The tab opens in iTerm or tmux if you use those,** and otherwise in Apple's Terminal, as a tab or a window in its dark Pro look. On Linux without tmux, your agent gives you a command to open it yourself.
- **This is an early version.** The real Claude Code and the real Codex have completed a requirement with it, on simulated Macs and with a scripted stand-in for the AI models. It has not been tested on real Macs with live agents yet.

## If something doesn't work

[AGENTS.md](AGENTS.md) lists the problems you may run into and how to fix them. Your agent can read it too, so you can ask it to fix the problem.
