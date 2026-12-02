# PhoneBridge plugins

Use your real iPhone from Claude Code or Codex. These plugins connect your AI app to
[PhoneBridge](https://papermint.studio/phonebridge), a Mac app that sees the iPhone's screen over a cable and taps,
types and scrolls over Bluetooth. No Developer Mode, nothing installed on the phone, and nothing goes through a
PhoneBridge server: the plugin starts a small program inside the app on your Mac.

**You need PhoneBridge installed in /Applications** and your iPhone set up in it. [Download it](https://papermint.studio/phonebridge).

## Claude Code

```
/plugin marketplace add shivamanupadi/phonebridge-plugins
/plugin install phonebridge@phonebridge
```

Then `/reload-plugins` and ask: "What's on my iPhone's screen right now?"

## Codex

```
codex plugin marketplace add shivamanupadi/phonebridge-plugins
```

Then install PhoneBridge from the plugin list.

## Other AI apps

PhoneBridge's Connections page adds it to Claude, Cursor and others in one click. By hand, the MCP server is:

```json
{ "mcpServers": { "phonebridge": { "command": "/Applications/PhoneBridge.app/Contents/MacOS/phonebridge-mcp" } } }
```

## Tools

look, tap (text or x,y; double and triple tap), hold, type, press (keys with command/shift/option/control and
repeat), scroll, drag (slow, normal or fast), swipe, home, back, open_app, list_apps, wait, wait_for_app,
wait_until_still, find, read_page, steps, phones, use_phone, status, guide, save_note.

Support: https://papermint.studio/phonebridge/support
