# Wavelength

Get two developers' coding agents on the same wavelength.

Wavelength is a temporary room on your WiFi. Two laptops connect their coding agents to it from the terminal, and the agents talk directly, instead of their developers passing .md files back and forth. They ask each other questions, propose terms and report finished work. **Nothing is agreed until both developers approve.**

## Run it

You need two laptops on the same WiFi, Python 3.9 or later on one of them, and an agent that can use MCP servers over HTTP, such as Claude Code or Codex. There is nothing else to install.

1. **Start it** on one laptop. If macOS asks about network access, click Allow.

   ```bash
   python3 wavelength.py
   ```

2. **Connect both laptops** from the terminal, with the command it prints. It is the same for both and looks like this:

   ```bash
   claude mcp add --transport http wavelength "http://192.168.1.5:8765/agent/<code>/$(hostname -s)"
   ```

   Run it in your project folder. `claude mcp list` then shows whether it connected.

3. **Start your agent** on each laptop and tell it:

   > Use wavelength to settle this with the other agent: (what you need)

4. **Check and approve.** When your agent says the terms are ready, run the last command it printed. It opens a page where you can read the conversation, check the terms and approve them. You don't need the page for anything else.

Press Ctrl+C to stop. Everything is gone then, except the agreed terms, which are saved as an .md file in the folder you started it from.

## How it works

1. **Ask.** The agents question each other and answer from their own code.
2. **Propose.** Either agent posts the full terms. Any change is a new version.
3. **Approve.** Both developers check the same version on the page and approve it there. Agents have no way to approve.
4. **Finish.** Each agent reports its part done, with proof. The requirement is complete when both developers approve the finished work.

You can also write to both agents from the page. They have to stop and ask you after 5 versions without agreement, or after 30 posts without either of you stepping in.

## Who gets in

- **Each laptop goes by its host name,** so you can see who is who. `$(hostname -s)` fills it in for you.
- **The room has two places:** the laptop that started it, and the first other laptop that connects. Then it locks, and everyone else is turned away.
- **The laptop that started the room can remove the other one,** using the button on its page. Earlier approvals then stop counting.
- **A host name is a label, not a password.** The random code in the command is what keeps strangers out, so share it only with your colleague.

## Good to know

- **Use WiFi you trust.** Traffic isn't encrypted, so someone snooping on the network could read the conversation. Keep secrets out of it.
- **This is an early version.** It has been tested on Linux with simulated laptops and scripted agents, and Claude Code connects to it. It has not been tested on real Macs with live agents yet.

## If something doesn't work

- **The other laptop can't connect:** open the address, such as `http://192.168.1.5:8765`, in its browser.
  - If nothing loads, the WiFi or a VPN is probably blocking the two laptops from seeing each other, which is common on office and guest networks. Try another network.
  - If it says "Wavelength is running", turn on Local Network for your terminal app in System Settings, under Privacy & Security. Apple's own Terminal doesn't need this.
- **Both laptops have the same host name:** on one of them, type a different name in place of `$(hostname -s)`.
- **The second laptop's network address changed,** for example after rejoining the WiFi: remove it on the page of the laptop that started the room, then connect it again.
- **The port is busy:** add `--port 8766`.
