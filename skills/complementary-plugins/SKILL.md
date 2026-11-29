---
name: complementary-plugins
description: List and install plugins that complement pipewire-audio: easy-effects-manager, home-audio. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `pipewire-audio` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `easy-effects-manager` | `danielrosehill` | Manage Easy Effects on Linux: maintain a preset library, install/export presets, bind autoload to specific mics, test input levels, and set up clean… | https://github.com/danielrosehill/Easy-Effects-Manager |
| `home-audio` | `danielrosehill` | Network speakers and multi-room audio across backends (Music Assistant, Lyrion/Squeezelite, Snapcast): install servers and clients, inventory, set… | https://github.com/danielrosehill/Home-Audio |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install easy-effects-manager@danielrosehill
   claude plugins install home-audio@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- pipewire-audio handles routing and devices, easy-effects-manager the presets and mic chains on them.
- pipewire-audio manages desktop audio, home-audio the network and multi-room speakers.
