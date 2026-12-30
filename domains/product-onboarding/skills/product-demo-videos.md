---
name: product-demo-videos
description: Use when making a narrated demo, tutorial or walkthrough video of a web app or software product with scripted browser recording, synthetic voice, captions and several languages. Also when a demo video has missing or cut-off sentences, voice out of sync with the screen, unreadable small text, or private data on screen. Italian triggers - video demo, video tutorial, registrare lo schermo, voce sintetica, sottotitoli.
---

# Skill: Product Demo Videos

## Description

Produces short narrated videos of a real product, repeatable from files. **Core rule: record the picture and the voice separately, join them step by step, then check the finished file, not its parts.**

Reply in the person's language. Follow the project's own rules where they differ, and say so.

## Expected inputs

- The product, the one result to show, the audience, the languages, and where the video will be published.
- A demo account with invented data, a spending limit if actions cost money, and the actions that are allowed.
- A voice whose terms allow publication. Clone a real voice only with that person's written consent.

## Produced outputs

For each language: MP4 with burned-in captions, MP4 without them, VTT file, transcript, cover image. Also the script, so that the video can be made again.

## Steps / Procedure

1. **Get approval for the limits first:** account, spending, what may be created or published. Stop after two failed attempts at a paid action. Delete nothing.
2. **Explore without recording.** Note the exact labels, waiting times and results. Say in the script only what you saw working.
3. **Write the script as data** (format below), 60 to 120 seconds, 6 to 10 steps. Write each language naturally; do not translate word for word.
4. **Record the picture** with an automated browser, in a clean profile and with the interface in the video's language. Write one line per event to `marks.csv`: `name,milliseconds`, for the start of each step, each click, and the end. Show a visible pointer and highlight each control before the click. Record long waits too; they are shortened later.
5. **Generate the voice, one file per sentence.** Transcribe each file back and compare it with the text. If the first or last word is clipped, generate the sentence between two throwaway sentences and cut only inside real silence.
6. **Fit the picture to the voice**, step by step. If the recording is longer, speed it up; if shorter, hold the last frame. Work step by step, so that drift cannot build up (commands below). To land a click on a word, take the word's time from the transcription and stretch the picture on each side of it.
7. **Zoom in.** Crop to the area being used, in 16:9 and at least 760 px wide from a 1920 px recording. Full-page interfaces are unreadable on a phone. Move the captions to the top when the control is at the bottom.
8. **Build one voice track** and join it to the picture (code below).
9. **Run the checks**, then give the files to a person to watch and listen to before publishing.

### Script format

```json
{"id": "publish-page", "language": "en", "title": "Publish your page",
 "pronunciation": [["example.app", "example dot app"]],
 "steps": [
  {"id": "intro", "card": true, "voice": ["Hi! Let's put a flower shop's page online."]},
  {"id": "publish", "title": "Publish", "zoom": [960, 0, 960, 540],
   "voice": ["We are in the editor, and the page is ready.", "At the top right, press Publish."],
   "anchors": [["publish", "click-publish"]]}
 ]}
```

One sentence is one caption of at most about 110 characters. Before each action, say where we are and why; then name the control by its exact label and position. This also helps people who cannot see the screen. `anchors` links a spoken word to an event name in `marks.csv`, so it survives a new take. Match the word without case or punctuation, use its first occurrence after the previous anchor, and stop the build if it is not found.

Leave about 0.3 s between sentences and 0.5 s before and after each step. A title card shows the product name and the result, and lasts as long as its sentence.

### Picture for one step

`R` is the recorded length and `T` the voice length with pauses, both in seconds. Adjust the crop to `zoom`.

```bash
# R > T: speed up. Set F to T/R
ffmpeg -y -ss "$START" -t "$R" -i take.mp4 -vf "crop=960:540:960:0,scale=1920:1080,setpts=$F*PTS,fps=30" -t "$T" -an -c:v libx264 -pix_fmt yuv420p step.mp4
# R < T: hold the last frame. Set PAD to T-R
ffmpeg -y -ss "$START" -t "$R" -i take.mp4 -vf "crop=960:540:960:0,scale=1920:1080,fps=30,tpad=stop_mode=clone:stop_duration=$PAD" -t "$T" -an -c:v libx264 -pix_fmt yuv420p step.mp4
```

Join the steps with the `concat` demuxer. Take the start time of every sentence and caption from the **measured** length of the encoded steps (`ffprobe`), not from the plan.

### Voice track

Do not join many voice clips with ffmpeg's `amix`: in production it dropped whole sentences at random, with no error. Place the samples in one array, then look for every sentence in the finished MP4.

```python
import json, re, subprocess, numpy as np
SR = 48000

def load(path):
    raw = subprocess.run(["ffmpeg", "-v", "error", "-i", path, "-map", "0:a:0", "-ac", "1", "-ar", str(SR),
                          "-f", "f32le", "-"], capture_output=True, check=True).stdout
    return np.frombuffer(raw, np.float32)

def build(video, clips, seconds, out):
    """clips: [(wav, start_seconds)]; video: silent file lasting `seconds`."""
    track, busy = np.zeros(round(seconds * SR), np.float32), 0
    for wav, start in sorted(clips, key=lambda c: c[1]):
        a, i = load(wav), round(start * SR)
        if i + len(a) > len(track):
            raise SystemExit(f"{wav} ends after the video")
        if i < busy:
            raise SystemExit(f"{wav} overlaps the sentence before it")
        track[i:i + len(a)], busy = a, i + len(a)
    pcm = ["-f", "f32le", "-ar", str(SR), "-ac", "1", "-i", "-"]
    log = subprocess.run(["ffmpeg", "-hide_banner", *pcm, "-af", "loudnorm=print_format=json", "-f", "null", "-"],
                         input=track.tobytes(), capture_output=True, check=True).stderr.decode()
    gain = -16 - float(json.loads(re.findall(r"\{[^{}]*\}", log)[-1])["input_i"])
    subprocess.run(["ffmpeg", "-v", "error", "-y", "-i", video, *pcm,
                    "-map", "0:v", "-map", "1:a", "-c:v", "copy", "-af", f"volume={gain:.2f}dB,alimiter=limit=0.8:level=false",
                    "-ar", str(SR), "-c:a", "aac", "-b:a", "160k", "-movflags", "+faststart", out],
                   input=track.tobytes(), check=True)

def missing(out, clips, seconds):
    """Start, middle and end of every sentence must be in the finished file, at the right time."""
    final, bad, n = load(out), [], int(.4 * SR)
    if abs(len(final) / SR - seconds) > .15:
        bad.append("audio and video lengths differ")
    for wav, start in clips:
        a = load(wav)
        loud = np.flatnonzero(np.abs(a) > 1e-3)
        if not len(loud):
            bad.append(f"{wav}: silent"); continue
        a0, a = loud[0], a[loud[0]:loud[-1] + 1]
        third = range(len(a) // 3, max(len(a) // 3 + 1, 2 * len(a) // 3 - n), n // 4)
        middle = max(third, key=lambda q: float(a[q:q + n] @ a[q:q + n]))  # loudest part: a pause proves nothing
        for part, q in (("start", 0), ("middle", middle), ("end", max(0, len(a) - n))):
            x, at, best = a[q:q + n], round(start * SR) + a0 + q, 0
            for shift in range(-960, 961, 24):
                y = final[max(0, at + shift):max(0, at + shift) + len(x)]
                if len(y) == len(x):
                    best = max(best, float(x @ y / (np.linalg.norm(x) * np.linalg.norm(y) + 1e-9)))
            if best < .7:
                bad.append(f"{wav}: {part} missing ({best:.2f})")
    return bad
```

Treat a non-empty result from `missing` as a failed build. Run it on every exported version, including the one without captions.

## Key patterns

- **Files decide what is rebuilt:** a changed sentence needs new voice, not a new recording.
- **Same steps, separate recordings** for each language, because labels and sentence lengths differ.
- **Contact sheet:** export one frame per step into a single image. It quickly shows wrong zooms, covered controls and private data.

### Checks before publishing

- [ ] `missing` returns nothing; audio and picture have the same length.
- [ ] Each caption's audio, transcribed from the finished file, has the right first and last words.
- [ ] Contact sheet: no email, balance, other customers, notifications, tokens or admin pages.
- [ ] Text is readable at phone size; captions do not cover the control being described.
- [ ] Every claim was seen working. Cuts, manual fixes and shortened waits that change the meaning are disclosed.
- [ ] Synthetic voice disclosed on the page and in the file metadata; current legal and platform rules checked.
- [ ] A person has listened to names, web addresses and the ending in each language.
- [ ] On a website: player controls, no autoplay, captions, transcript, cover with alternative text, file served from your own site. An embedded video platform may set cookies: check consent rules first.

Report separately what a tool checked and what a person checked.

## Common pitfalls to avoid

- Treating "no one at the screen" as "no one checks". Production can run alone; publishing cannot.
- **Recording a real account and planning to blur it later.** Use a demo account. If only a real one exists, stop and ask; then record in a separate profile and hide private areas before recording starts.
- Copying or publishing the browser profile: it contains sign-in sessions. Keep it out of version control and backups that others can read.
- Choosing "the first" notification or result when several jobs run together: find it by name.
- Repeating a take in the same folder while the recorder still has its files open: use a new folder.
- Promising times or prices in the voice: they become wrong before the video does.
- Uploading because the build passed. Publishing always needs a clear yes from the owner.

## Usage examples

```text
"Make a 90-second demo of our booking app in Italian and English, for our site and YouTube."
"Some sentences are missing from our tutorial video. Find out why and rebuild it."
```

## Related skills

- [Guided Product Tours](guided-product-tours.md)

## Source

Extracted from a bilingual series of product tutorials, rewritten to be project-neutral.
Evidence: the picture commands and voice-track code were run on generated test clips, including a damaged file and overlapping sentences that must be rejected. Recording and voice tools vary, so they are described rather than supplied.
Date: 2026-12-30
