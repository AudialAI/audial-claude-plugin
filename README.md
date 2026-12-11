# Audial

[Audial](https://audialmusic.ai?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin) is a Claude plugin that connects Claude to Audial's hosted audio tools and adds a skill that routes each request to the right one. It gives Claude the ability to split stems, analyze tempo, key and loudness, find the sections, tempo and bars of a song or a loop of 30 s or less in about half a minute and add audio features, tags or timed lyrics to that analysis, master a mix, make sample packs from a finished track or a short loop, convert audio to MIDI, and turn a one-shot sample into a Vital or Serum 2 synth preset. It works in Claude chat, Cowork and Claude Code.

## How it works

- The plugin connects Claude to Audial's hosted MCP server. Nothing runs on your computer.
- The first time you use an Audial tool, Claude asks you to sign in with your Audial account. Jobs run on that account and also appear in your Audial dashboard.
- Attach a song, a stem or a single sound to the chat and ask in plain words. Audial runs the job on its own servers and returns the result files, which stay available for 24 hours. The direct web address of an audio file works too (not a web or streaming page).

Audio you attach is sent to Audial's servers over an encrypted connection and processed there; see the [privacy policy](https://www.audialmusic.ai/legal/privacy). Adding features, tags, lyrics or a sample pack to an analysis sends nothing more. When tagging, Audial's servers look up the track's title and artist in a public music database; that lookup gets the title and artist, never the audio.

## Getting started

Once the plugin is listed, add it from the Claude directory. The first time you use an Audial tool, Claude asks you to sign in with your Audial account. Other ways to connect Audial to Claude are on the [Audial MCP page](https://www.audialmusic.ai/integrations/mcp-server#connect-chatgpt-claude).

## Requirements

- An Audial account ([sign up](https://audialmusic.ai?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin)). New accounts include a few free runs; more runs need an Audial subscription. Tempo and key readings never count as a run.

## What it adds

- The `audial` MCP server connection: stem splitting, tempo and key, song sections with audio features, tags and timed lyrics, mastering, sample packs, MIDI, resynthesis to Vital or Serum 2 presets, and tools to check a job, your runs left, your account and the service status. Every job counts as one run except tempo and key readings. On the free runs an analysis and everything added to it (features, tags, lyrics, a sample pack) count once; on a subscription each add-on is its own credit. Mastering needs a reference track: a finished, mastered song in a similar style.
- An `audial` skill that routes requests to the right tool and reports the result files.

## Your files

Attach the file to the chat; Claude sends it to Audial for you. Where you can't attach one, give the direct web address of the audio file instead. Files up to 100 MB: WAV, MP3, AIFF, FLAC, M4A, OGG or AAC audio, and MIDI.

Since version 0.6.0 this plugin connects to Audial's hosted server, so after updating from an earlier version you sign in once with your Audial account.

---

Powered by [Audial](https://audialmusic.ai?utm_source=github&utm_medium=readme&utm_campaign=claude-plugin).
