# PhoneBridge: an MCP server for your real iPhone

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-shivamanupadi-phonebridge-plugins-87b7af95/badge.svg)](https://www.tensorblock.co/mcp/servers/github-shivamanupadi-phonebridge-plugins-87b7af95)

Let Claude Code, Claude, Cursor, Codex and any other MCP app **see and use a real iPhone**: look at the screen, tap,
type, scroll, swipe and open apps, the way you would.

- **Nothing installed on the iPhone.** No test runner, no companion app, no jailbreak.
- **Developer Mode stays off.** It works on your everyday phone.
- **Local.** The MCP server runs on your Mac. Nothing goes through a PhoneBridge server.
- **It asks first.** Taps on Send, Pay, Delete and Allow wait for your yes on the Mac.

![PhoneBridge while Claude Code uses an iPhone: the phone's screen on the left, each step in plain words on the right, and a Stop button](assets/working.jpg)

This repository holds the plugins for Claude Code and Codex. They connect your AI app to
[PhoneBridge](https://papermint.studio/phonebridge), a Mac app. The app is paid ($49 once, free to try for 3 days); the
plugins here are MIT.

## How it works

Most ways to drive an iPhone go through Apple's UI testing framework, which needs Developer Mode and a test runner
signed and installed on the phone. PhoneBridge uses two things every iPhone already does:

1. **The cable carries the screen.** Plug in, tap Trust, and the screen arrives on the Mac up to 60 times a second.
2. **Bluetooth carries the touch.** The Mac pairs with the iPhone as a mouse and keyboard, like an accessory.
3. **The Mac reads the picture.** Apple's Vision finds every line of text and where it is, and buttons without words
   (back, Share, +, ×) are found and numbered. So the AI can tap *Continue* by its words instead of guessing a point.

After every action PhoneBridge looks at the screen again and tells the AI what changed.

## Install

**1. Get the app.** [Download PhoneBridge](https://papermint.studio/phonebridge) (macOS 14.4 or later, Apple silicon
and Intel), put it in Applications, plug in your iPhone and follow the two setup steps.

**2. Add it to your AI app.** PhoneBridge's Connections page has one switch each for Claude Code, Claude, Cursor and
Codex. Or by hand:

### Claude Code

```
/plugin marketplace add shivamanupadi/phonebridge-plugins
/plugin install phonebridge@phonebridge
```

Then `/reload-plugins`. Without the plugin:

```
claude mcp add --scope user phonebridge -- "/Applications/PhoneBridge.app/Contents/MacOS/phonebridge-mcp"
```

### Codex

```
codex plugin marketplace add shivamanupadi/phonebridge-plugins
```

Then install PhoneBridge from the plugin list.

### Cursor, VS Code, Windsurf, Gemini CLI and other MCP apps

```json
{
  "mcpServers": {
    "phonebridge": {
      "command": "/Applications/PhoneBridge.app/Contents/MacOS/phonebridge-mcp"
    }
  }
}
```

**3. Ask.** "What's on my iPhone's screen right now?"

## Things to ask

- "Open Settings on my iPhone and tell me how much storage is left."
- "Open my app from TestFlight, go through sign-up with a made-up name, and tell me anything that looks broken."
- "Set an alarm for 6:30 on weekdays."
- "Check whether there is an iOS update."
- "Find the setting for Live Activities and show me where it is."

## Tools

| For | Tools |
|---|---|
| Seeing | `look` (a picture plus every line of text and where it is), `zoom`, `find`, `read_page` (a whole scrolling page) |
| Touching | `tap` (by words or x,y; double and triple tap), `hold`, `drag`, `swipe`, `scroll`, `scroll_to` |
| Typing | `type`, `press` (keys with command, shift, option, control, and repeat) |
| Getting around | `open_app`, `home`, `back`, `list_apps` |
| Waiting | `wait`, `wait_until_still`, `wait_for_app` |
| Several actions in one call | `steps` |
| Several iPhones (up to 5) | `phones`, `use_phone`; every tool also takes `phone`, so helper agents can each work their own |
| Working with you | `ask_user` (Face ID, a code, a question), `point` (shows you where something is), `record` (a short video) |
| Know-how | `guide` (notes on Apple's apps, WhatsApp, Instagram, YouTube, Gmail), `save_note`, `status` |

## You stay in charge

![PhoneBridge stopping before a send, with a card asking Press Send? Yes, press it or No](assets/ask.jpg)

- A tap on Send, Buy, Pay, Delete or Allow stops and waits for your yes on the Mac.
- Each iPhone app is Free, Ask first or Off limits. Banking, payment, crypto and password apps start off limits.
- Stop is in the window and the menu bar. Take over gives you the phone with your Mac's mouse and keyboard.
- Every step is shown in plain words as it happens, and kept in History.

## Good to know

- It needs a Mac, and the iPhone stays plugged in.
- Typing uses US keyboard characters for now.
- The screen is read as a picture, so each step takes a second or two and there is no accessibility tree.
- Built and tested on an iPhone 15 Pro running iOS 27.
- No account and no analytics. PhoneBridge goes online only for its licence check and updates. What the AI sees of
  the screen goes to the AI app you chose.

## More

- [Everything PhoneBridge does](https://papermint.studio/phonebridge)
- [How to let Claude Code use a real iPhone](https://papermint.studio/phonebridge/claude-code-iphone)
- [Have an AI agent test your app on a real iPhone](https://papermint.studio/phonebridge/test-ios-app-on-real-iphone)
- [Setup and help](https://papermint.studio/phonebridge/support) · [Privacy](https://papermint.studio/phonebridge/privacy)
