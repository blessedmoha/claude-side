# claude-side

A small side panel for Claude Code that runs in any terminal. It was made for Zed, which has no usage bar, agent list or suggested replies.

```
 USAGE                           4s ago
 Session (5hr)                      79%
 ██████████████████████████████░░░░░░░░
 resets 11:40 PM (1h 29m)

 AGENTS (1)
 ● Update the test suite             4m

 SUGGESTED REPLY
 yes, run the tests
 press c to copy
```

Unofficial. Not made or endorsed by Anthropic or Zed.

## Install

Needs Node.js 22 or newer, and a Claude Code login (run `claude` once and sign in). Copying needs `wl-clipboard`, so it works on Linux with Wayland only.

```sh
git clone <this repository> claude-side
cd claude-side
npm install
node claude-side.mjs /path/to/your/project
```

The path is the folder you use Claude Code in. Without one, it uses the current folder.

## In Zed

Add this to `settings.json`, open the terminal with Ctrl+` and start the panel in it:

```json
"terminal": { "dock": "right", "default_width": 380 }
```

## Keys

| Key | What it does |
| --- | --- |
| `c` | Copy the suggested reply |
| `s` | Suggest another one |
| `r` | Refresh usage |
| `q` | Quit |

## What it reads and sends

- It reads the chat files in `~/.claude/projects` for the folder you give it. It does not change them.
- Usage is read through the official Claude Agent SDK with your existing login: about every 15 seconds while Claude works, every minute while it is idle, and right after a turn ends. One Claude Code process stays open for this. Failed reads slow down by themselves.
- After Claude finishes a turn, the end of that chat (your last message and the reply) goes to Claude Haiku to write the suggestion. This uses a little of your plan limit. `SUGGEST=0` turns it off.

## Limits

- The usage call is marked experimental in the SDK and can break with an update.
- The agent list is worked out from the chat files. An agent that writes nothing for 10 minutes drops off until it does.
- It follows the newest chat in the folder.

## License

MIT
