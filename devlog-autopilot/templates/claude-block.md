
## Devlog (marketing from day one)

Every screenshot or recording goes into `devlog/<YYYY-MM-DD>-<feature>/` (gitignored, never
committed) at full resolution, portrait for phone games. It feeds {{GAME}}'s posts on
Instagram, TikTok and YouTube Shorts ({{HANDLES}}).

Read `SOCIAL_TASTE.md` first: it says what the owner keeps and what they call skit.

**Catch the cool things without being asked.** Whenever a session builds or sees something
that looks or feels good on screen (a new effect, a boss, a level, a UI moment, a funny bug,
a clear before/after), take the shot or a 5–15 s clip then and there, and add one row to the
**Material bank** at the bottom of `SOCIAL_LOG.md` (date, folder, what is cool). Then, if `notify` is on in devlog.config.json, send a
PushNotification "New material: <what> · <folder>" and show the still or clip (`![](/abs/path.mp4)`) in the reply. If `quick_sort` is on,
ask Good / Meh / Bad / Redo at the end of the turn and retake at once on Redo.
When the shots show a feature, fix or balance change, add `notes.md` there: what is shown,
why it changed, bugs found, what was faked or test data. Pure debugging shots need nothing.

A clip must say something: what happens and why one should care, taken from the game's own story or
rules (the devlog-autopilot skill, "A Reel that says something"). A clip must feel alive: the camera moves gently the whole time, one way and smoothly, never still on
someone sitting still (only a before/after keeps it fixed).

Capture here: {{CAPTURE_COMMANDS}}
What to capture, which platforms and the posting rhythm: `devlog.config.json` (change it with `/devlog-autopilot`).

Planning, packaging and the posting reminder: the `devlog-autopilot` skill. Never publish
anything without the owner's yes for that post.
