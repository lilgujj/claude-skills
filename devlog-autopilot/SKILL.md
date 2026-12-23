---
name: devlog-autopilot
description: Sets up and runs "marketing from the first line of code" for a game project - a gitignored devlog/ capture folder, a CLAUDE.md block that makes every session record cool moments on its own, a social log (post plan + material bank), ready-to-paste post folders for Instagram, TikTok and YouTube Shorts, and a scheduled posting reminder. Use when the user runs /devlog-autopilot, starts a new game repo and wants devlog/social media set up, or asks to plan, package or remind about devlog posts.
---

# Game devlog

Talk to the owner in their language: translate every label, option and notification below.

Goal: the owner never has to say what to record. Sessions catch good moments themselves,
a reminder says "post this today" with everything ready to paste, and the owner only
uploads by hand. Nothing is ever published without the owner's yes.

Pick the mode from the request: **setup** (first run in a repo), **settings**
(`/devlog-autopilot` in a repo that is already set up, or "settings"), **sort**, **plan**,
**package**, **status**.

File names below are defaults; `files` in the config can point elsewhere (log, taste,
stories). All choices live in `devlog.config.json` at the repo root (committed; shape in
`templates/devlog.config.json`). Reminders and sessions read it every time, so a change
there applies from the next reminder on.

## Settings (the panel)

Show the current settings as 3–5 short lines, then open AskUserQuestion with the current
value marked "(nu)" as the first option of each question:
- Round 1: **Story** (Off / Every day / Weekdays / Weekends) · **Story time** (07:00 / 08:00 /
  12:00 / 20:00) · **Clip days** (Sun/Tue/Thu / Mon/Wed/Fri / Every day / Once a
  week, Sun) · **Clip time** (18:00 / 12:00 / 20:00 / 07:00).
- Round 2: **Platforms** (multiSelect: Instagram, TikTok, YouTube Shorts) · **Capture
  material** (Automatically / Only when I ask) · **Sort** (Sunday evening / Friday / Off) · **Notify on new material** (On / Off) · **Quick sort right away** (On / Off) · **Captions** (Draft in my voice / I write my own) · **Post types** (multiSelect: Reels,
  Carousels, Before/after, Bug of the week) · **Reminders** (On / Paused).
"Other" answers are free text (e.g. "tue and sat 19:30"); parse them.
Then write `devlog.config.json`, update the Rhythm line in `SOCIAL_LOG.md`, and re-sync
the reminders (below) only if a day, time, on/off or pause changed. Reply in one line
with what changed.

## Setup (once per repo)

1. If `devlog.config.json` exists, go to **Settings** instead. If the repo already has its
   own devlog setup (a log, a story series, reminders), adopt it: point `files` in the
   config at the existing files and `reminders` at the existing task ids, add only what
   is missing, and never create a second reminder for the same thing.
2. Ask in one AskUserQuestion round what can't be inferred: the game's name and handles
   (free text via Other), then run the **Settings** rounds with the defaults (story every
   day 07:00, clips Sun/Tue/Thu 18:00, all three platforms, automatic capture).
3. Detect how the game runs (Expo/RN simulator, web, Godot, Unity, Unreal, desktop) from
   the repo and pick the capture commands from **Capture** below.
4. Create, filling `{{…}}`:
   - `devlog/` and add `devlog/` to `.gitignore` (media never goes in git).
   - `devlog.config.json`; `SOCIAL_LOG.md` from `templates/social-log.md`; `SOCIAL_TASTE.md` from `templates/taste.md`.
   - Append `templates/claude-block.md` to the repo's `CLAUDE.md` (create it if missing).
5. Sync the reminders. Take the first shot right away into `devlog/<today>-day-one/` and
   add it to the Material bank. Reply in one or two lines.

## Reminders (sync)

Three scheduled tasks, titled "<game>: story", "<game>: posta" and "<game>: sortera"
(weekly, `sort` day/time, `templates/sort-reminder-prompt.md`), in T3 Code via
`list_scheduled_tasks` / `schedule_task` / `delete_scheduled_task` (otherwise the
`schedule` skill / CronCreate). Story: `templates/story-reminder-prompt.md` at story.time
on story.days. Posts: `templates/reminder-prompt.md` at posts.time on posts.days. Update
the existing task rather than adding a second; delete it when that part is off; disable
both when paused. Store their ids in `devlog.config.json` under `reminders`.

## Sort (weekly, the taste loop)

Agents capture freely; nothing becomes a post until the owner has sorted it. Run when the
sort reminder fires or the owner says "sortera".
1. Take the unsorted Material bank rows (no verdict). For each, show the best still (or a
   frame from the clip) embedded as an image with one line on what it is.
2. AskUserQuestion, up to 4 items per round: **Good** (keep for posts) / **Meh** (keep, low
   priority) / **Bad** (drop) / **Redo** (good idea, bad shot: retake). Other = a reason.
3. Write the verdict in the bank row's Verdict column. Bad rows move to a "Sorted out"
   list (files stay on disk). Redo rows go to "Retake" with what to fix.
4. Append what was learned to `SOCIAL_TASTE.md` (committed): a short rule per pattern,
   e.g. "Good: big effects close up, portrait" / "Bad: menus with test data, tiny UI".
   Merge into existing rules instead of growing a list; keep it under ~30 lines.
   When a Bad or Redo is about the game itself, not the shot (the scene looks dull, the
   effect is weak, the UI is unreadable), say so and offer one fix in a single
   AskUserQuestion: **Fix the game** (write a short `<THING>_PLAN.md` with what looks
   wrong and the change, then start a background agent on it, or hand it to the
   current session if idle) / **Plan only** (write the plan, nothing else) / **Skip**.
   Content can't be better than the game, so this is the most valuable answer in a sort.
Only Good and Meh rows may be planned into posts.
5. Keep reading cheap: move posted plan rows and Sorted out lines older than 30 days to
   `SOCIAL_LOG_ARCHIVE.md` (never read unless asked), so SOCIAL_LOG.md stays short. Reply in one line: kept/dropped/retakes.

## Capture

Full resolution, portrait for phone games. Folder: `devlog/<YYYY-MM-DD>-<feature>/`.
- iOS simulator: `xcrun simctl io booted screenshot <f>.png` / `xcrun simctl io booted recordVideo --codec h264 <f>.mp4` (Ctrl-C to stop). In T3 Code prefer the device tools.
- Android emulator: `adb exec-out screencap -p > <f>.png` / `adb shell screenrecord`.
- Web: headless Playwright `page.screenshot` / `recordVideo` (never pop a window up).
- Desktop / engines (Godot, Unity, Unreal, Electron): `screencapture -l <windowid> <f>.png`
  and `screencapture -v -l <windowid> <f>.mov` on macOS, or the engine's own capture
  (Godot `--write-movie`, Unity Recorder). Window id: `osascript`/`GetWindowID`.
- Convert: `ffmpeg -i in.mov -c:v libx264 -pix_fmt yuv420p -vf scale=1080:-2 out.mp4`.

## Rules every session follows (they live in the CLAUDE.md block)

- Read `SOCIAL_TASTE.md` before capturing and follow it: shoot what the owner has kept,
  skip what they called Bad, and retake the "Retake" items when that part is on screen.
- If `capture` is `auto` in devlog.config.json, catch the cool things unasked: a new effect, boss, level, UI moment, a funny bug, a
  before/after. Shot or 5–15 s clip then and there, plus one row in the Material bank.
- Right after a new bank row, if `notify` is on: send a PushNotification ("New material:
  <what> · <folder>") and embed the still or the clip itself (`![](/abs/path.mp4)` plays
  in T3 Code) in the reply. One notification per moment, not per file.
- If `quick_sort` is on: at the end of that turn (never mid-task, so work isn't blocked),
  ask Good / Meh / Bad / Redo for the new material in one AskUserQuestion. Write the
  verdict and taste rule as in **Sort**. On Redo, ask what's wrong (Other) and retake it
  right then while the scene is still set up. If the problem is the game, not the shot,
  offer the fix as in **Sort**. Unanswered items wait for the weekly sort.
- A clip must feel alive: the camera is always moving a little, in one direction and without
  stopping (swing round the subject, then in), and something in the scene moves too. No
  still camera on someone sitting still, no plain straight push in. Smooth all the way:
  start after any jerk and check the clip frame by frame. The face or thing it is about must
  be clearly seen at the end. Only a before/after keeps the camera fixed.
- A feature, fix or balance change with shots gets `notes.md`: what is shown, why it
  changed, bugs found, what was faked/test data.
- Debug-only shots need no notes and no bank row.

## Plan

Read `SOCIAL_LOG.md`. Turn bank rows into two weeks of posts on the post days, mixing
types: Reel (8–25 s, hook in first second), carousel (up to 10 images, 4:5), before/after,
"bug of the week", timelapse, milestone. One row per post in the plan table with its
folder and the source clips/seconds it uses (no clip used twice by accident). Move used
bank rows up. Ask the owner once to OK the plan.

## Package (one post)

In `devlog/<date>-<post>/instagram/`:
- media: `01-reel.mp4` (1080×1920, H.264, ≤60 s) or `NN-slide.jpg` (1080×1350).
- `caption.txt` (Instagram: hook line, 2–4 short lines, 5–10 hashtags),
  `tiktok.txt` (shorter, ≤5 hashtags; a carousel starts with "Title:" ≤90 chars, then
  "Description:", since TikTok photo posts have a title field), `youtube.txt` (title ≤100 chars, then description;
  Reels only).
- When a post is ready, also copy its media to the owner's **posts folder** (config
  `files.postsFolder`, default `~/Desktop/<Game>-posts/`), named `<n> - <date> - <title> (Reel|Carousel).mp4`
  (a carousel as a folder of its images), so the upload dialog finds it without digging.
- **Voice-over** (optional): the owner records lines (one per beat) as an .m4a and sends it.
  Write 5-6 short lines with energy: a personal hook in the first second ("I made a game
  where..."), true game-feel facts, no filler. Show the current video before they record.
  Time each beat to its spoken line, keep music low under the voice, and make the clip show
  what the line names at that word.
- Captions in English unless the owner says otherwise. Honest: say when something is
  work in progress; never show test data as real players.
- **The owner's voice, not an AI's.** `captions` in the config: `draft` (default) or
  `own`. With `own`, leave each text as a one-line prompt of what the clip shows and only
  fill hashtags and settings. With `draft`, write from the **Voice** section of the taste
  file (their real captions and rules) and avoid the usual AI tells: no em dashes, no
  "dive into", "level up", "journey", "game-changer", no emoji unless their voice uses them.
- Before a post counts as ready, show its caption and title and ask **Use** / **Edit** /
  **Write my own**. Their final text is what ships. When they edit or write their own,
  save that text as an example under **Voice** and add a short rule for what changed
  (e.g. "shorter, no question at the end", "lowercase, one hashtag line"). Keep the last
  ~5 examples, so the drafts sound more like them each time.

## Stories (daily)

A season = 30 days in `devlog/<date>-stories-s<N>/stories.json`:
`[{ "day": 1, "date": "YYYY-MM-DD", "title": "...", "image": "instagram/01-<date>.jpg", "text": "..." }]`.
One 1080×1920 frame per day from the bank, readable in one second (a single strong image +
a few words), "Day N" numbering. A story may tease that day's clip; keep teases true.
Make the next season when the story reminder says the current one ends.

## Remind

The scheduled reminder (templates/reminder-prompt.md) finds today's planned row and
replies with the folder, the file to upload and every caption/title/setting per platform
in code blocks. When the owner schedules several posts at once, group by **platform**, not
by post: all Instagram posts (date, file link in the posts folder, caption), then all YouTube,
then all TikTok, so they can finish one app at a time. When the owner says "uppladdat"/"posted", write the date in the Posted
column. Never post or publish anything yourself.
