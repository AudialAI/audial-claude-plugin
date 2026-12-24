---
name: audial
description: Use when the user wants to remove or isolate the vocals in a song (an acapella or an instrumental), split it into stems, find a song's BPM, key, sections, audio features, tags or lyrics, find a loop's tempo and bars, master a mix to a reference track, make a sample pack, convert audio to MIDI, turn a one-shot into a Vital or Serum 2 synth preset, or mash up two songs (one song's beat under another song's vocals). Routes each request to the right Audial tool and explains results.
---

# Audial tools

Audial's tools run on Audial's servers. Users usually attach the audio to the chat: send
it with `upload_file` and pass the id it returns as `file_path`. The direct web address of the
audio file itself works as `file_path` too (for `mashup`, as `song_a_file` and `song_b_file`). Web pages and streaming pages (YouTube, Spotify,
SoundCloud) can't be used. Files up to 100 MB: WAV, MP3, AIFF, FLAC, M4A, OGG or AAC
audio, and MIDI for melodies. Audial's servers can't read a path on the user's computer, so if
the user gives one, ask them to attach the file instead.

Results come back as files that stay available for 24 hours. Give the user every file, saying
what each one is.

| User wants | Tool | Notes |
|---|---|---|
| separate vocals/drums/bass, "remove vocals", change tempo/key of stems | `stem_split` | `full_song_without_vocals` gives an instrumental |
| a quick tempo or key reading | `analyze` | fastest; answer from `metadata` |
| song sections, arrangement, bars; a loop's tempo and length in bars | `segment` | about half a minute; keep the `analysis_id` it returns. A clip of 30 s or less is a loop: one `LOOP` section, `structure` "loop"; under 1.5 s is refused |
| energy, danceability, loudness, mode, key | `audio_features` | song and each section |
| genre, mood, instruments, a written description of the track | `tag_audio` | |
| lyrics, the words of a song, a transcription of the vocals | `get_lyrics` | timed lines |
| louder/polished mix, "master this" | `master` | needs a reference track (a finished, mastered song in a similar style): ask for one if they haven't given it |
| drum hits, loops, sample pack | `generate_samples` | from a finished track or a short loop; a loop's pack adds drum loops in a `drum_loops` folder |
| audio → MIDI, the notes of a part | `generate_midi` | |
| synth patch from a sample | `sound2vital` | default; one isolated sound, not a loop; free Audial Synth plugin |
| Serum / Serum 2 preset from a sample | `sound2serum` | one isolated sound, not a loop; opens in Xfer Serum 2, no plugin needed |
| a mashup: one song's beat under another song's vocals | `mashup` | song A (`song_a_file`) gives the beat, song B (`song_b_file`) the vocal: if it isn't clear which is which, ask. Whole songs, over 30 s and at most 10 minutes, that the user has the rights to. A few minutes; `ableton_project: true` adds an Ableton Live project. Pass on the tempo, keys and any warning in `summary` |
| a job that was still running | `check_job` | pass the `job_id` the tool returned |
| a sample pack or analysis that timed out | `pipeline_status` | pass the `pipeline_id` |
| runs left this month | `usage` | |
| which Audial account is connected | `account` | |
| whether Audial's tools are up | `service_status` | |

Jobs take from a few seconds (tempo and key) to a few minutes (stems, mastering). When a job
outlasts the call, the tool returns a `job_id`: tell the user it is still running and call
`check_job` with it until the result arrives. Starting the tool again would start a second job.

`segment` returns an `analysis_id`. When the user then asks for features, tags, lyrics or a
sample pack of the same track, pass that `analysis_id` to `audio_features`, `tag_audio`,
`get_lyrics` or `generate_samples`: nothing is fetched again. Without one, those tools take
the file and run `segment` first. Tags, lyrics and sample packs need the track's stems, which
Audial makes after each analysis, so right after a new one they wait a few minutes; say so if
the user is waiting. If one of them fails or times out after analysing a file, its error gives
the new `analysis_id`: retry with that, not with the file.

A track with no steady beat (a voice note, an a cappella, a drone, a rubato piano piece) still
analyses: its `metadata.analysis` has `no_beat: true`, no sections or beat grid, and a tempo and
key read from the audio, so call the tempo approximate. Lyrics, tags and audio features still work on
it; a sample pack doesn't, since sample packs are cut on the beat.

`sound2vital` and `sound2serum` model one isolated sound: a single note, chord stab or hit,
ideally 1-4 seconds and dry, 20 seconds at most. A loop, melody or drum pattern gives a poor
preset even under 20 seconds, so if the file looks like one (a tempo or "loop" in its name is a
clue), say so before running it and suggest trimming it to one note. If a result's `summary`
says the match is weak, or the user says it sounds wrong, check whether the input was a single
sound before anything else.

Every job counts as one run except `analyze`, which never counts, and `mashup`, which counts as 4 (on a new account's free runs, all of them). A job that fails gives its run back, unless an earlier part of it was already delivered (for example a sample pack whose analysis and stems finished). Each add-on on an analysis
(features, tags, lyrics, a sample pack) counts as one run too. On a new account's free runs, an
analysis and everything added to it count once. A call refused before the job starts does not
count. New accounts get a few free runs, then need an Audial subscription. If a tool
returns a subscription or limit message, relay it as it is and stop.

The first time an Audial tool is used, the app asks the user to sign in with their Audial
account. Jobs run on that account and also appear in the user's Audial dashboard.
