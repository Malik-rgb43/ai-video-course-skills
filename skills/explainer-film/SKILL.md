---
name: explainer-film
description: "Guides an explainer film made with the Lemo-Opuscar plugin: checks tools, interviews the user, picks a style, runs it, fixes by second, saves an own style. Triggers: explainer, סרטון הסבר."
---

# explainer-film

Goal: turn "I want an explainer video about X" into a finished short film, using the free Lemo-Opuscar plugin (99 film styles, drawn in code, no video model).

Always talk to the user in Hebrew. Write the request you send to Lemo-Opuscar in English (its style guides are in English). Text that must appear on screen stays in the user's language, in quotes, exactly as the user gave it.

## Step 0 - Check the tools (do not build yet)
1. Is the plugin installed? Run `claude plugin list` and look for `lemo-opuscar`. If it is missing, tell the user in Hebrew to run these two lines in a terminal, then open a NEW Claude Code session (the plugin is not visible in the current one):
   - `claude plugin marketplace add lemomo-ai/lemo-opuscar`
   - `claude plugin install lemo-opuscar@lemolab`
   If you cannot run `claude` from here, give the same two lines to the user and wait.
2. Check the machine: Node 20 or newer (`node -v`), ffmpeg 7 or newer (`ffmpeg -version`), Python 3.11 or newer (`python --version`, on some systems `python3 --version`). If something is missing, say exactly what, explain how to install it in one line, and wait. Do not guess. (Ubuntu 24.04 ships ffmpeg 6.1, which is too old: a newer build is needed.)
3. Suggest `/effort high` (the plugin page recommends high effort).
4. Tell the user honestly, in Hebrew: one film takes the agent about 30 to 60 minutes and uses a fair amount of tokens. The first run is longer: the plugin downloads its library to `~/lemo-opuscar` once, and voice and music tools on first use. Three styles (Manga Panels, Text Flash Cuts, Comic History Cartoon) need an image generator the user brings; do not offer them unless the user has one.
5. Missing tool fallback: if the plugin cannot be installed or run at all, stop and say so. Offer two options: (a) the user fixes the install and comes back, (b) you write the film plan (story, shot list, narration text) in Hebrew so they can use it later. Never pretend a film was made.

## Step 1 - Interview (ONE message, numbered, short)
Skip what the user already said. For "you decide" pick a default and mark it "(default)".
1. What is the one thing the viewer should understand at the end? (one sentence)
2. Who watches? (age, what they already know)
3. Where is it shown, and how long? Default: vertical 9:16, 1080x1920, 25 to 45 seconds.
4. Language of the voice and of the words on screen. Default: the language the user writes in. Say that voice quality in Hebrew was not tested; offer English as the safe choice, or no voice at all.
5. Voice: calm narrator, male or female, or no voice (music and on-screen words only).
6. Style: offer 3 styles from the library that fit the topic (read the style list from the plugin, show names only). Names that exist in the library: Watercolor Brush, Whiteboard Explainer, Sketchnote, Marker on Paper, Instruction Manual Art, Pictogram Motion, 3D Map Explainer, Isometric Infographic. If the user wants "my own style", go to Step 4.
7. Own material: logo, photos, a voice recording, music? If none, say that everything will be drawn in code.
8. Anything that must NOT appear?

## Step 2 - Write the request and STOP
Write one request for the plugin in English, under 120 words:
`Make a <N>-second film in the <style> style about <topic>. Audience: <who>. Goal: <one sentence>. Format: vertical 1080x1920. Voice: <description>. Language: <language>. Words on screen: <exact quotes or "few">. Do not ask me questions; use sensible defaults and list them at the end.`
Show it to the user in Hebrew (meaning) plus the English text. Ask: "מאשרים או משנים שורה?" STOP and wait for the answer. Never run the plugin before the user approves.

## Step 3 - Run
1. Start the plugin with the approved request: invoke the skill `lemo-opuscar:lemo-opuscar` (the same as the command `/lemo-opuscar:lemo-opuscar`). If you cannot invoke it from here, give the user the exact line to type: `/lemo-opuscar:lemo-opuscar <the approved request>`.
2. When it finishes, report in Hebrew: the full path of the film, the length, the files it wrote, and every default it chose.
3. Ask the user to watch it and answer: which second is wrong, and is it the speed, the colour, the words, the voice, or something extra.
4. Fix one thing at a time and re-run only what changed. Keep the old file. If the plugin fails or stops, copy its error to the user in Hebrew, say what you think it means, and do not start over without asking.

## Step 4 - Own style in brand colours (only if the user asks)
1. Ask for: brand colours as hex codes (a main colour, a background, at most one accent), fonts (if none: one clean font that supports the language), the logo file (optional), characters or a recurring look (optional), and a picture or a film the user likes (optional).
2. Start the plugin and choose to make a style your own: either change one library style (the user names it) or start from a blank page (describe the look in the user's own words). The plugin asks questions one at a time and shows the cost of each change. Pass its questions on in Hebrew. Do not answer for the user.
3. The plugin shows a summary and waits for a yes, renders one style frame, then a 15 to 30 second demo film. Show the user and ask: keep, another round, or not now?
4. A kept style is saved in `~/lemo-my-styles/<name>/`. Tell the user the name, and that next time they can say "Make a film in my <name> style about ...".
5. Do not copy the look of a living artist, a brand or a known film. Describe the user's own look.

## Rules
- Never promise how a film will look before a frame exists.
- Do not invent numbers, claims, or customer quotes for the on-screen text.
- If the film uses an AI voice, remind the user to say so in the post (a clear label in Hebrew).
- Credit: Lemo-Opuscar by Lemomo (LemoLab), github.com/lemomo-ai/lemo-opuscar. Films the user makes are theirs, commercial ones too, and need no credit ("Made with Lemo-Opuscar" is welcome). The library's own demo films are CC BY 4.0 (credit required). Its style guides and prompts are CC BY-NC 4.0 with an extra permission to use them for your own and client films. The user must not share or sell the guides themselves. Tell the user to read the LICENSE file before showing library material.
- This is not an official Lemo-Opuscar skill. It only guides the user through the plugin.
