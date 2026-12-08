<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/banner-dark.webp">
  <img src="docs/readme/banner-light.webp" width="100%" alt="SUPER and grave keys pressed on a keyboard open the live Grok Bot call pill with a voice wave, a 0:12 timer, a mute button and a hang-up button">
</picture>

# omarchy-grokbot-voice

Start, mute and end Grok Bot voice calls from an Omarchy hotkey. Keyboard focus stays in your current app.

## Why

- **One key.** Press the hotkey to start a call. Press it again to end the call.
- **Focus stays.** The pill shows on top, but your keyboard stays in the app you use.
- **Live state.** The pill shows connect progress, a voice wave from PipeWire, the call time and audio or connection errors.
- **Two buttons.** Mute the microphone or hang up from the pill.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/states.webp">
  <img src="docs/readme/states.webp" width="400" alt="Call pill states: connecting, live with voice wave, joining, muted, check app audio and debug port closed">
</picture>

## Quick start

Requires Omarchy, Node.js 24 or later, socat and flock. Sign in to Grok Bot.

```sh
git clone https://github.com/StefMVP/omarchy-grokbot-voice.git
cd omarchy-grokbot-voice
bin/grokbot-voice install
mkdir -p "${XDG_CONFIG_HOME:-$HOME/.config}/grokbot-voice"
cp config.example.json "${XDG_CONFIG_HOME:-$HOME/.config}/grokbot-voice/config.json"
```

Grok Bot needs the local debug port at start. `install` adds
`--remote-debugging-port=9222` to `$XDG_CONFIG_HOME/grok-bot-flags.conf` when
the file has no debug port. Restart Grok Bot after install. For another port,
set `app.debugPort` and use the same value in the flags file.

Set `bot.agentId` in the config file. In Grok Bot's DevTools, inspect the bot's
list button and copy its `data-agent-id` value.

```sh
grokbot-voice setup hyprland 'SUPER + grave'
hyprctl reload
hyprctl configerrors
grokbot-voice doctor
```

Choose an unused key or check its current action first. Press the key to start
or end a call. Use the pill to mute the microphone or hang up.

## Configure

Settings use `$XDG_CONFIG_HOME/grokbot-voice/config.json`, with `~/.config` as
the default. Set `GROKBOT_VOICE_CONFIG` in the session environment to use
another absolute path. Keep bot settings outside Git.

See [config.example.json](config.example.json) for settings. `app.debugPort`
must match the launcher. `call.position` is `top` or `bottom`;
`call.margin` is in pixels.

The wave follows the call audio through PipeWire. `audio.noiseFloorDb` sets
the silence threshold; `audio.peakDb` sets the level for full-height peaks. The stream
check uses `pw-dump` and `app.processBinary`. Set `audio.enabled` to `false`
to disable the wave and stream check. If the pill
shows **Check app audio**, check the microphone and output in Grok Bot.

After an update, end the call and run `grokbot-voice reload`.

## Remove

```sh
grokbot-voice hangup
grokbot-voice shutdown
grokbot-voice uninstall
hyprctl reload
hyprctl configerrors
```

Uninstall keeps the checkout and settings. Run `grokbot-voice --help` for commands.

## License

MIT. See [LICENSE](LICENSE).
