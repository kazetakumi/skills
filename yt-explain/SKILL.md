---
name: yt-explain
description: Fetch a YouTube video's transcript and explain its key ideas as few points in Simplified Technical English (ASD-STE100), then offer to save them as an HTML note. Use when the user pastes a YouTube URL and asks to explain, summarize, teach, or break down the video in simple terms (e.g. "teach me this like I'm dumb", "key ideas of this video").
---

# yt-explain

Turn a YouTube video into a few key ideas in Simplified Technical English. Show them in chat. Save them as HTML only if the user says yes.

## Steps

1. Reduce the URL to `https://www.youtube.com/watch?v=<id>`. Drop tracking params.
2. Fetch the transcript with the `yttdl` skill into the scratchpad. Never save it in the project.

```bash
uv run --project ~/.claude/skills/yttdl yttdl "<url>" -o "<scratchpad>/transcripts" --translate en
```

3. Get the title and channel:

```bash
yt-dlp --no-warnings --skip-download --print "%(title)s" --print "%(channel)s" "<url>"
```

4. Read `<scratchpad>/transcripts/<id>.txt` in full. Find the ideas that matter. Drop intros, ads, and small talk.
5. Write the points (rules below).
6. Show the points in chat. Then ask: "Do you need me to write the HTML?" Stop and wait for the answer.
7. If the user says yes, save the same points as HTML (rules below) and show the file path. Otherwise, write no file.

If the user already asked for the HTML in the request, do not ask. Write it after the points.

If a fetch fails, report the error. Never guess the content from the title.

## Writing rules

Write in ASD-STE100 (Simplified Technical English), the same subset as Rule 4 in CLAUDE.md.

- One line: what the video is about.
- Use as few numbered points as possible. Merge related ideas. Cut every point that is not vital. Most videos need 3-6.
- Keep exact numbers, names, and tools from the video. Never invent any.
- Short sentences: descriptions 25 words or fewer, instructions 20 words or fewer.
- One idea per sentence. Write sequential steps as separate sentences.
- Active voice. Use the imperative for instructions.
- Simple tenses. No `-ing` form unless it is part of a name.
- Use the same word for the same thing every time. Do not use synonyms for variety.
- Noun clusters of three words or fewer.
- One topic per paragraph, six sentences or fewer.
- Put warnings and cautions before the step they govern.
- Complete sentences. Keep the articles. Be specific, not vague.
- Add headers only if the video has clearly separate parts.
- End with: "If you remember one thing: ...".
- No preamble. No recap. No praise for the video.

## HTML file (only after a yes)

- Folder: `yt-notes/` in the working directory. Create it if missing.
- File name: slugged video title only, e.g. `how-i-make-25-lakh-month-through-ai-agents.html`. Lowercase, ASCII, hyphens, no trailing hyphen. If the file exists, overwrite it.
- Build from [TEMPLATE.html](TEMPLATE.html). Fill the title, the one-line summary, the points, and the reference section.
- The sticky left nav appears only when the page has headers. Otherwise remove the nav and use one centred column.
- Reference section: title, channel, video link, date fetched (`date +%F`).
- The transcript is never included in the page.
- HTML-escape every value from the video before you put it in the page: title, channel, URL, and text. Escape `&`, `<`, `>`, `"`, and `'`. Python: `html.escape(value, quote=True)`. Write formatting tags yourself. Never copy tags from the video.

## Example points

**About:** A boss shows how his small team earns money when computers do the boring work.

1. Put every job in one of three boxes. In box 1, a person does the job. In box 2, the computer does most of it and a person checks. In box 3, the computer does all of it.
2. Give the computer the job you repeat most. That job uses the most time.
3. An "AI agent" is a computer program that has one job. A person checks its work.

If you remember one thing: give boring, repeated jobs to the computer.
