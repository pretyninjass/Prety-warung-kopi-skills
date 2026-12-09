# Openverse Media for Warung Kopi Prety

## What this skill does

- Find free music, sound effects, and images that are safe to use in Warung Kopi Prety episodes, using Openverse.
- Openverse is a search engine for Creative Commons media, run by WordPress. It searches sources such as Freesound, Flickr, and Jamendo.
- Use it only for background music, ambience, and sound effects. Do not use it to replace the AI video clips from skill 01 and 02.

## How to search

- Use the Openverse API at `https://api.openverse.org/v1/audio/` for audio and `https://api.openverse.org/v1/images/` for images.
- No API key is needed for a small search. Anonymous requests are rate limited, so keep searches to a few per episode.
- Search in English for the best results, even though the episode voiceover is in Indonesian.

## Verified example

- A search for `coffee shop` on 2026-12-09 returned 201 audio results, including "Coffee Shop Ambiance.wav" by digifishmusic, license CC-BY 4.0, from Freesound, file `https://cdn.freesound.org/previews/32/32490_29541-hq.mp3`.
- Check the license on every result before using it. CC0 needs no attribution. CC-BY needs the creator name in the caption or video credits.

## Search terms for Warung Kopi Prety

- Ambience: `coffee shop ambiance`, `cafe morning`, `espresso machine`
- Music: `lofi cafe`, `acoustic morning`, `chill coffee`
- Sound effects: `coffee pouring`, `cat meow`, `cash register`, `door bell`
- Images, only if a thumbnail is needed: `coffee stall`, `indonesian coffee shop`

## Rules

- Prefer CC0 first, then CC-BY. Never use a result marked with NC or ND if the episode will be used commercially.
- Download the file from the `url` field in the API result, not from a random re-upload.
- Keep the attribution exactly as the API returns it, in the `attribution` field, and paste it into the episode credits.
- Keep music quiet under the voiceover. Ambience is for the background, not the lead sound.
- If the API returns no result, try a shorter English term, such as `coffee` instead of `coffee shop morning lofi`.

## Example API calls

```
curl -s "https://api.openverse.org/v1/audio/?q=coffee%20shop%20ambiance&page_size=5&license_type=commercial"
curl -s "https://api.openverse.org/v1/audio/?q=lofi%20cafe&page_size=5&license=by"
curl -s "https://api.openverse.org/v1/audio/?q=cat%20meow&page_size=5&license=cc0"
```

## Source

- Openverse website: https://openverse.org/
- Openverse code: https://github.com/WordPress/openverse
- This skill is an adaptation for Warung Kopi Prety. The full Openverse codebase was not copied into the bundle, because it is a large web application, not a skill.
