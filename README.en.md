# instagram-reel-reader

[Türkçe](README.md) | **English**

A skill made for all those "comment and I'll send you the skill" posts on places like Instagram: just send the video and tell Claude "find the skill in this video and install it".

Reads an Instagram reel or post link: caption, stats and a contact sheet of video frames. The Turkish skill is in `SKILL.md`, the English one in `SKILL.en.md`.

## Install

```powershell
git clone https://github.com/synex77/claude-skill-instagram-reel-reader.git "$env:USERPROFILE\.claude\skills\instagram-reel-reader"
```

To use the English version:

```powershell
Copy-Item "$env:USERPROFILE\.claude\skills\instagram-reel-reader\SKILL.en.md" "$env:USERPROFILE\.claude\skills\instagram-reel-reader\SKILL.md" -Force
```

Written for Windows 11. Folder paths and preferences in the files come from the original setup; adjust them for your computer. Models and programs are not included.
