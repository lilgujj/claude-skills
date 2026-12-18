# Claude skills

Skills for [Claude Code](https://claude.com/claude-code), made while building my game
[Undor](https://undor.app/play) alone.

## devlog-autopilot: marketing from the first line of code

You make the game. Your Claude Code sessions make the content.

And because every clip comes from you actually playing what you just built, you get to know
your own game while you make it. Playtesting and content become the same thing.

- **Catches the cool moments itself.** When a session builds something that looks good on
  screen (a new effect, a boss, a funny bug), it takes the screenshot or clip into
  `devlog/` and adds it to a material bank. You never have to remember to record.
- **Learns your taste.** It asks Good / Meh / Bad / Redo, and writes what you keep and skip
  into a taste file that every later session reads.
- **Plans and packs the posts.** Caption, hashtags and a ready-to-upload folder for
  Instagram, TikTok and YouTube Shorts, plus a reminder on your posting days.
- **Never posts for you.** You upload by hand; nothing is published without your yes.

### Install

    git clone https://github.com/lilgujj/claude-skills.git
    ln -s "$PWD/claude-skills/devlog-autopilot" ~/.claude/skills/devlog-autopilot

Then run `/devlog-autopilot` inside your game's repo. The first run sets everything up; later
runs open the settings.
