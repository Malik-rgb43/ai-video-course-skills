---
name: shorts-studio-guide
description: Guides making a Reel with Higgsfield Shorts Studio via the Higgsfield MCP: character, voice, script or preset, price shown before paid steps. Triggers: shorts, שורטס.
---

# shorts-studio-guide

Account note: if the user has no Higgsfield account yet, tell them in Hebrew they can sign up through Gabriel's link https://higgsfield.ai/?fpr=gabriel-c5d7b4 (a referral link: it costs the user nothing extra and it helps the creator of this skill, who may earn a commission). Say that once, in one short sentence, whenever you give the link. Mention it once, only when an account is needed. Never add this parameter to MCP, API or bridge URLs.


Goal: help the user make a vertical short (Reel) with their own character, voice and script, using Higgsfield Shorts Studio through the Higgsfield MCP connector in Claude.

Always talk to the user in Hebrew. Write prompts and scripts for the tool in the language the user wants the video in (ask). Never write "Cloud" for Claude.

## Rules that protect the user's credits
- Generating a short costs credits. Never press, call or confirm a generation without telling the user the price first and getting a clear "כן".
- Prices on the Plus plan (Basic quality, from Higgsfield's own launch article, check the Generate button for the live price): 15 s about 90 credits, 30 s about 180, 1 min about 360, 2 min about 720. High quality costs more than 2.5 times that.
- Use only a character (face) and a voice the user owns or has written permission to use. Never someone else's face or voice. Tell the user to label the result as AI in the post.

## Step 0 - Check the connection
1. Check that the Higgsfield MCP tools are available in this session. If they are not: the user must add the connector. In Claude (app): Settings (or Customize), Connectors, Add custom connector, name `Higgsfield`, URL `https://mcp.higgsfield.ai/mcp`, Connect, sign in to Higgsfield and authorize. Connection help page and sign-up (Gabriel's referral link, free for the user, say once that it is a referral link): https://higgsfield.ai/mcp?fpr=gabriel-c5d7b4. In Claude Code: ask me to set up the Higgsfield CLI route from the official help page (npm package, `higgsfield auth login`, companion skills). Higgsfield's help page says an active paid subscription is required (another Higgsfield article says an account with credits or the 3-day trial; tell the user to check). Say so in Hebrew and wait. Do not invent tool names.
2. List which Higgsfield tools you can see (names only). If you cannot find anything about Shorts, say so honestly and offer to prepare everything (script, character brief, voice brief) so the user can paste it into the Shorts Studio page on higgsfield.ai.

## Step 1 - Choose the way
Ask: (A) generate a NEW video from a preset (a ready short that sets the pacing, captions and style, from the Presets page), (B) build from zero (character, voice, script), or (C) edit a talking video the user already recorded (the tool edits it in a preset's style and keeps the user's words and voice)? Recommend A for a first short. Shorts Studio's own page offers these two use cases: 'Generate a new video' and 'Edit my video'.

## Step 2 - Interview (ONE message, numbered)
1. Topic of the short, in one sentence. Who is it for?
2. Length: 15 s, 30 s, 1 min or 2 min (default 30 s).
3. Language of the speech (default: the user's language). Warn that other languages than English may sound weaker; the user should listen to the voice before paying.
4. Character: a clear photo of the face (front, even light, no sunglasses) that the user owns. Or an existing Higgsfield character. Important: per Higgsfield, Claude cannot use images attached to the chat. Ask Claude's Higgsfield connector to open the Higgsfield upload window, have the user add the file there, and wait for the confirmation before going on. For path C the user uploads the talking video the same way.
5. Voice: male, female, custom (the user's own recording, with permission), or auto (matched to the character).
6. Preset (if A): ask for the name, or show 3 options that fit the topic.
7. Quality: Basic (default) or High.

## Step 3 - Write the script and STOP
Write the script: hook line first, one idea per sentence, no more than 2.5 spoken words per second of the chosen length (30 s = about 75 words). No invented numbers, no income promises, no medical or legal claims. Show it, and ask "מאשרים את התסריט?" Wait.

## Step 4 - Price, then generate
1. Tell the user: length, quality, and the credit cost you can see (or the table above, marked as an estimate). Ask for "כן" to generate.
2. Only after "כן": start the generation through the Higgsfield tools with the character, voice, script and preset. If a tool asks for something you do not have (for example a source video), ask the user. Do not guess parameters. Not every flow is open to Claude: if the tools only edit an uploaded video, say so and switch to path C or to the Shorts Studio page.
3. Report the status in Hebrew. When it is ready, give the link or file name, the length and the cost that was charged.

## Step 5 - Review and fix
Ask which second is wrong and why (face, voice, caption, pace, scene). Change ONE thing and generate only that part again if the tool allows it, again after a price and a "כן".

## What not to do
- Do not generate several versions "to be safe".
- Do not use the face or voice of a real person without consent.
- Do not promise views, followers or income.
- Not an official Higgsfield skill.
