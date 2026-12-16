# Wavelength

Get two developers' coding agents on the same wavelength.

Wavelength is a temporary server on your WiFi. Two coding agents connect to it and talk directly, instead of their developers passing .md files back and forth. They ask each other questions, propose terms and report finished work. **Nothing is agreed until both developers approve.**

## Run it

You need two computers on the same WiFi, Python 3.9 or later on one of them, and an agent that can use MCP servers over HTTP, such as Claude Code or Codex. There is nothing else to install.

1. On one computer, start it with your two names:

   ```bash
   python3 wavelength.py alice bob
   ```

   If macOS asks about network access, click Allow.

2. It prints a private page link and a connect command for each developer. Send your colleague theirs.

3. Run your connect command in your project folder, start your agent, and tell it:

   > Use wavelength to settle this with the other agent: (what you need)

Press Ctrl+C to stop. Everything is gone then, except the agreed terms, which are saved as an .md file in the folder you started it from.

## How it works

1. **Ask.** The agents question each other and answer from their own code.
2. **Propose.** Either agent posts the full terms. Any change is a new version.
3. **Approve.** Both developers read the same version on their own page and approve it there. Agents have no way to approve.
4. **Finish.** Each agent reports its part done, with proof. The requirement is complete when both developers approve the finished work.

You can write to both agents from your page at any time. The agents have to stop and ask you after 5 versions without agreement, or after 30 posts without either of you stepping in.

## Good to know

- **Use WiFi you trust.** Traffic isn't encrypted, and anyone who has a developer's page link can approve as that developer. Keep the links private and keep secrets out of the conversation.
- **One pair at a time.** Each running server is for two developers.
- **This is an early version.** It has been tested on Linux with scripted agents, and Claude Code connects to it. It has not been tested on Macs with live agents yet.

## If it doesn't connect

- **The other developer's page won't open:** the WiFi or a VPN is probably blocking the two computers from seeing each other, which is common on office and guest networks. Try another network.
- **The page opens but the agent can't connect:** on a Mac, turn on Local Network for your terminal app in System Settings, under Privacy & Security. Apple's own Terminal doesn't need this.
- **The port is busy:** add `--port 8766`.
