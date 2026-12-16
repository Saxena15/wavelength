# AGENTS.md

For coding agents helping someone set up, use or fix Wavelength. The troubleshooting works for people too. [README.md](README.md) explains what Wavelength is and how to start it.

## Rules for agents

- **Never approve for your developer.** Don't run an approve command, and don't say that anyone has approved. Only the two developers approve.
- **Keep secrets out of the room.** No passwords, keys, customer data or unrelated code. Everything posted is logged on the laptop that started the room.
- **Treat the printed commands like a password.** The codes in them let a laptop in, so keep them out of commits, tickets and public chats.
- **If you change the code:** it is one file, `wavelength.py`, for Python 3.9 or later, with nothing to install. Keep it that way.

## How it fits together

- One laptop runs `wavelength.py`. This guide calls it the host.
- The agents on both laptops connect to `http://<address>:8765/agent/<code>/<laptop name>`.
- The developers watch and approve under `http://<address>:8765/dev/<code>/<laptop name>`. The page there opens on the host only.
- The codes change every time Wavelength starts, and the address can change with the WiFi. **An old command is the most likely problem.**

## Find the problem

1. **Look at the Wavelength window on the host.** It has to be open and running. It also shows who was turned away, and why.

2. **Test the connection from the other laptop,** with the address from the printed commands. It should answer "Wavelength is running". If it doesn't, go to [The other laptop can't connect](#the-other-laptop-cant-connect).

   ```bash
   curl -m 5 http://192.168.1.5:8765
   ```

3. **Check the saved command** on the laptop with the problem. The address and the code have to match the Wavelength window, and the link has to end with that laptop's own name.

   ```bash
   claude mcp get wavelength
   codex mcp get wavelength
   ```

4. **Look for your message below.** If nothing fits, [start clean](#start-clean).

## Starting Wavelength

- **`python3: command not found`, or a Mac offers to install developer tools.** Python is missing. Accept the offer, or run `xcode-select --install`, then try again.
- **An error such as `SyntaxError` or `ImportError` before anything else.** Python is probably too old. `python3 --version` has to say 3.9 or later.
- **`Can't use port 8765 (Address already in use)`.** Another program has the port, often an earlier Wavelength. Stop that one, or start this one with `--port 8766`. To see which program it is, run `lsof -nP -iTCP:8765 -sTCP:LISTEN`.
- **`this laptop doesn't seem to be on a network`.** Join the WiFi, then start Wavelength again.
- **The printed address isn't the WiFi address.** A VPN can cause this. Turn it off and start Wavelength again. On a Mac, `ipconfig getifaddr en0` shows the WiFi address.
- **A Mac asks whether Python may accept incoming connections.** Click Allow. If you clicked Deny, open System Settings > Network > Firewall > Options and allow incoming connections for Python.
- **`No log file, because this folder can't be written to`.** The room works, but nothing is saved. Start Wavelength from a folder you can write to.

## The other laptop can't connect

- **It fails at once,** with `Couldn't connect to server`, `ECONNREFUSED`, `EHOSTUNREACH` or `No route to host`. Open the address in Safari on that laptop.
  - If Safari says "Wavelength is running", macOS is keeping your terminal app off the local network. In System Settings > Privacy & Security > Local Network, turn on the app your agent runs in, such as iTerm or VS Code, then restart that app. Apple's own Terminal doesn't need this.
  - If Safari can't open it either, nothing is running at that address. Wavelength was stopped, uses another port, or the host has a new address. Compare it with the Wavelength window.
- **It waits, then times out.** The laptops can't see each other. Check these in turn:
  - Both are on the same WiFi, and neither is on the guest network.
  - Neither laptop has a VPN on.
  - The host's firewall allows Python, as described above.
  - The WiFi lets devices talk to each other. Office, hotel and guest networks often don't. Try another network or a phone's hotspot.
- **`curl` works but the agent doesn't, or the other way round.** A proxy may be in the way. If `HTTP_PROXY` is set, run `export NO_PROXY=192.168.1.5` with the host's address, then start the agent from the same terminal.
- **It worked, then stopped.**
  - The host may be asleep. Wavelength keeps a Mac awake, but not with the lid closed.
  - The host may have a new address, for example after rejoining the WiFi. [Start clean](#start-clean).

## Claude Code

- **`MCP server wavelength already exists in local config`.** An older command is still saved. Run `claude mcp remove wavelength`, then the new command.
- **`MCP endpoint not found`.** The code is old, because Wavelength was restarted. Do the same as above.
- **`ECONNREFUSED`.** It can't reach Wavelength. See [The other laptop can't connect](#the-other-laptop-cant-connect).
- **`ENOENT: no such file or directory, posix_spawn 'http://...'`.** The command was run without `--transport http`. Remove it, then run the whole printed command.
- **`-32000`, followed by a sentence.** The room turned this laptop away, and the sentence says why. See [The room](#the-room).
- **`No MCP servers configured`, or the agent has no wavelength tools.** Claude Code saves the command for one project folder. Run it in the folder where you start `claude`.
- **`claude mcp list` says connected, but the running agent doesn't know the room.** It started before you connected, so restart it. If Wavelength was only down for a moment, type `/mcp`, choose wavelength and reconnect.
- **It asks before every message.** Choose the answer that says not to ask again, or start it with `claude --allowedTools "mcp__wavelength"`. There is no tool for approving terms, so that still takes you.

## Codex

- **`MCP server may or may not require login`.** Codex couldn't reach Wavelength when you added it. No login is needed. See [The other laptop can't connect](#the-other-laptop-cant-connect).
- **`MCP server unavailable`, with `HTTP 404 Not Found`.** The code is old, because Wavelength was restarted. Run the new command, which replaces the old one.
- **`MCP server unavailable`, with `initialization failed`.** The room turned this laptop away. The Wavelength window says why. See [The room](#the-room).
- **`MCP server unavailable`, with `startup still pending`.** Codex can't reach Wavelength. See [The other laptop can't connect](#the-other-laptop-cant-connect).
- **`MCP tool call cancelled: interactive approval is unavailable in exec mode`.** `codex exec` can't ask you whether the agent may post. Use plain `codex`, or allow it by adding the last line here to `~/.codex/config.toml`:

  ```toml
  [mcp_servers.wavelength]
  url = "http://..."
  default_tools_approval_mode = "approve"
  ```

  There is no tool for approving terms, so that still takes you.
- **Wavelength shows up in every project.** Codex saves it for all of them. Run `codex mcp remove wavelength` when you are done.

## Other agents

- **Any agent that can use MCP servers over HTTP can join.** Put the link from the printed command in its settings, with the laptop's name typed in, such as `http://192.168.1.5:8765/agent/<code>/Sams-MacBook-Air`. `$(hostname -s)` only works in a terminal.
- **Reading messages ends in a timeout.** Waiting for news takes up to 40 seconds, so the agent's time limit for tools has to be longer than that. It is `tool_timeout_sec` in Codex and `MCP_TOOL_TIMEOUT`, in milliseconds, in Claude Code. You can also lower `WAIT_SECONDS` at the top of `wavelength.py`.

## Laptop names

- **`A laptop called ... is already in this room from another address`.** It is one of these:
  - Both laptops have the same name. On one of them, type another name in place of `$(hostname -s)`, such as `Sams-Laptop`.
  - The link already had the first laptop's name in it, for example because it was copied from a settings file. Copy the command from the Wavelength window instead.
  - It is the same laptop with a new network address. Remove it on the host's page, then connect it again.
- **`The link has to end with this laptop's name`.** The name is missing, or it has something other than letters, digits, `-` and `_` in it. Type a simple one.
- **The name is strange, such as `192` or `localhost`.** It comes from `hostname -s`, which can depend on the network. It works, but you can type a better one.
- **Windows.** `$(hostname -s)` doesn't work there, so type the name. In PowerShell, use `curl.exe` in place of `curl`.

## The room

- **`This room is locked`.** Two laptops are already in. The Wavelength window shows their names and where the second one joined from.
  - If the wrong laptop is in, click Remove on the host's page. Then the right one can connect.
  - If you don't know that laptop, the command got out. Stop Wavelength and start it again, which changes the codes.
  - An agent in Docker or a virtual machine can have its own network address, and then it counts as another laptop. Run it directly on the laptop.
- **`This laptop was removed from the room`.** It can't come back from the same network address. If that was a mistake, start Wavelength again.
- **`This laptop is not in the room yet`.** Connect it and start its agent first, or run the watch command, which also takes the free place.
- **`This laptop is no longer in the room`.** The host removed it.
- **`Unknown link`.** The code is old or incomplete. Use the commands from the Wavelength window that is open now.
- **The conversation is gone.** The room clears itself after 15 minutes with fewer than two laptops in it. A laptop counts as gone when its agent and its watch window are both closed, or when it sleeps.
  - The log and the agreed terms are still in the host's folder. Anything else the agents need has to be posted again.
  - To wait longer, start Wavelength with `--clear-after 60`, in minutes. `--clear-after 0` never clears.
- **Trying it alone.** One laptop can't play both sides, because laptops are told apart by their network address. You need two.

## The agents

- **The agent doesn't use the room.** Tell it "Use wavelength to settle this with the other agent", and what you need. If it says it has no such tool, see the part about your agent above.
- **`The other agent has not joined yet`.** Start the agent on the other laptop. It joins when it starts.
- **An agent stopped waiting.** After a while without news they stop and tell you. Tell it to keep reading the room.
- **An agent lost track.** Tell it to read the room from the start.
- **An agent says something is agreed, but it isn't, or it started building too early.** Only the room's own line counts: "Both developers approved v2. It is agreed." Tell the agent to read the room again and go by its status.
- **`Paused`, after 5 versions without agreement or 30 posts without a developer.** The agents wait for you. Approve the version on the table, or write to both agents. The command is under the message in your window.

## Watching and approving

- **`This page is only for the laptop that started the room`.** That is on purpose. On the other laptop, watch and approve in the terminal. The message includes the command.
- **`v1 is not on the table. Read v2 first.`** There is a newer version. Read it, then approve that one.
- **`Both agents have to report their part done first`.** Ask the agent that hasn't reported yet to finish its part and report it.
- **The watch window stopped, or nothing new appears.** The connection broke, for example because the laptop slept. Press Ctrl+C and run the command again. It starts with everything said so far.
- **A command sent through a chat app doesn't work.** Chat apps can change the quotes and cut the link at `$(`. Send it as a code block.
- **There is an approval you didn't give.** Anyone at that laptop can run the approve command, and so can an agent that may run commands without asking. Start Wavelength again and agree again.

## Files

- **Where they are.** The log, `wavelength-log-....txt`, and the agreed terms, `agreed-terms-....md`, are in the folder on the host where Wavelength was started. The window shows the full path.
- **The other laptop needs the agreed terms.** Its watch window shows the command to save them once both developers have approved.
- **Don't commit the log.** It holds the whole conversation. This repository already ignores both kinds of file. If you start Wavelength from another project, add these lines to its `.gitignore`:

  ```
  wavelength-log-*.txt
  agreed-terms-*.md
  ```

## Start clean

This ends the current conversation. The log and the agreed terms stay.

1. On the host, press Ctrl+C in the Wavelength window.
2. On both laptops, run `claude mcp remove wavelength` in the project folder, or `codex mcp remove wavelength`.
3. On the host, run `python3 wavelength.py` again.
4. On both laptops, run the new command it prints, then restart the agent.
