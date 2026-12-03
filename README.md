# gj-audio

Audio files for the Gaionancho Jhelo app, served with GitHub Pages. The app reads `audio.json`
and streams the MP3s listed in it.

## Add a recording
1. Encode to 64 kbps mono MP3 (about 1-2 MB per song):
   `ffmpeg -i input.wav -ac 1 -b:a 64k a-1-tune.mp3`
2. Put the file in this folder. Name it after the song id: `a-1-tune.mp3`, `a-1-music.mp3`.
3. Add it to `audio.json` (song id -> list of recordings, shown in this order):
   ```json
   {
     "a-1": [
       { "label": "Tune only", "file": "a-1-tune.mp3" },
       { "label": "With music", "file": "a-1-music.mp3" }
     ]
   }
   ```
4. Commit and push. The app picks it up on next launch (after Pages redeploys, ~1 minute). No app update needed.

Song ids are the lowercase hymnal codes used in the app, e.g. `a-1`, `c-17`, `g-2`.

## Dummy test files
`test-*.wav` and the matching `audio.json` entries (a-1, a-2, g-2) are generated tones used to
test the player. Delete them and replace with real recordings when ready.

## Music notes (sheet music)
Page images listed per song in `notes.json`, in page order (PNG/JPG, white background works best):
```json
{ "a-1": ["a-1-p1.png", "a-1-p2.png"] }
```
`test-notes-*.png` are generated dummy pages for testing the layout. Replace them with real scores.

## Song titles & lyrics (`songs.json`)
Edit a title or lyric here and the app shows it on next launch, with no new build. Songs listed
here override the app's built-in ones; anything not listed keeps the built-in version.
```json
{
  "sections": { "A": 36, "B": 12 },
  "songs": [
    {
      "id": "a-1",
      "title": "Amchea Bapan amkam apoileam",
      "lyrics": {
        "refrain": ["line 1", "line 2"],
        "refrainAfterVerse": 1,
        "verses": ["line 1\nline 2", "line 1\nline 2"]
      }
    }
  ]
}
```
`sections` (optional) is how many hymns each letter has; numbers without details show as
"Title pending". `code` and `letter` are worked out from the id (`a-1` -> `A-1`, `A`).

## Sunday schedule (`schedule.json`)
Replaces the app's built-in schedule. One entry per Sunday or feast day, in any order:
```json
{
  "entries": [
    { "date": "2026-12-06", "songs": [{ "id": "a-1" }, { "id": "b-10", "note": "Slok 5" }] }
  ]
}
```
Song entries may carry `category` (e.g. "Proves") and `note` (e.g. "Slok 5"). Dates are `YYYY-MM-DD`.

## Home screen (`home.json`)
Optional notice banner and verse of the day (`null` hides them):
```json
{ "notice": "Choir practice moved to Friday.", "verse": { "text": "...", "reference": "John 3:16" } }
```
