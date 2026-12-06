---
name: hook-brain
description: Tests 3 hooks for one Reel with the Higgsfield Virality Predictor, builds a score table and graph, and picks the best hook. Triggers: hooks, virality, ויראליות, הוק, מוח, תבדוק הוקים.
---

# hook-brain

Account note: if the user has no Higgsfield account yet, tell them in Hebrew they can sign up through Gabriel's link https://higgsfield.ai/?fpr=gabriel-c5d7b4 (a referral link: it costs the user nothing extra and it helps the creator of this skill, who may earn a commission). Say that once, in one short sentence, whenever you give the link. Mention it once, only when an account is needed. Never add this parameter to MCP, API or bridge URLs.


Always talk to the user in Hebrew. Short, plain sentences. Write in English only what must be copied (prompts, file names).

Goal: for ONE Reel, compare 3 different hooks with the Higgsfield Virality Predictor and recommend one. The tool gives a PREDICTION from a modeled audience, not a fact. Say so in the final answer.

## Before you start
1. Check that Higgsfield is connected (MCP server https://mcp.higgsfield.ai/mcp) and that a tool named `virality_predictor` exists in your tool list. If it is missing, do NOT invent results. Tell the user how to connect (Claude > Customize > Connectors > Add > Add custom connector > that URL; in Claude Code: `claude mcp add --transport http higgsfield https://mcp.higgsfield.ai/mcp`; Connection help page and sign-up (Gabriel's referral link, free for the user, say once that it is a referral link): https://higgsfield.ai/mcp?fpr=gabriel-c5d7b4), or offer the manual route: the user uploads each clip at https://higgsfield.ai/apps/virality-predictor and sends you the numbers (a screenshot or typed). Then continue from Step 4 with those numbers.
2. The tool takes clips up to 15 seconds only (any format, vertical or horizontal). Each hook clip should be the first 3 to 8 seconds of the Reel (the hook itself), same length for all three if possible.
3. Running the tool may use credits, and the cost is not shown in advance. Before the FIRST run, say in Hebrew: "הבדיקה עלולה לעלות קרדיטים. שלוש בדיקות. להמשיך?" and wait for a yes. Never run it again without asking. If the Higgsfield tools show a credit balance, show it before and after.

## Step 1: collect the three hooks
Ask (numbered, short):
1. What is the Reel about, in one sentence? Who is it for?
2. Do you already have 3 hook clips (file paths)? If yes, go to Step 2.
3. If not: do you have the 3 hook TEXTS? If not, offer to write 3 different ones. Make them truly different (a question, a number, a claim), not three rewordings. Do not promise results. Show them and wait for approval.
Then tell the user to record or cut 3 clips, one per hook, each up to 15 seconds, and send the paths. Stop and wait.

## Step 2: check the files
For each clip check the length (up to 15 s) and that the file opens. Name them hook1, hook2, hook3. If a clip is too long, ask the user to trim it. Do not trim by yourself without telling them. Never use someone else's video.

## Step 3: upload, then run, one clip at a time
The Higgsfield tool is remote and cannot read chat attachments. It needs a Higgsfield `media_id` for each clip.
1. Upload each clip: if you can read the local file (Claude Code), call the Higgsfield `media_upload` tool with the file name, PUT the bytes to the returned `upload_url` (curl), then call `media_confirm` with type video. If the clip is at an https URL (up to 50 MB), `media_import_url` is simpler. If you cannot read the file, use `media_upload_widget` (type video) and ask the user to pick the file in the small window.
2. After the user's yes (Before you start, item 3), call `virality_predictor` with action `create`, model `virality_predictor` and medias `[{"role": "video", "id": "<media_id>"}]`. Run hook1, then hook2, then hook3.
3. For each clip write down exactly what the tool returned: overall score (0 to 100), hook score, hold rate, the peak hook second, the brain-region bars, and any curve over time. Copy numbers exactly. If a number is missing, write "לא הוחזר". Never fill a gap.
If an upload or a run fails, tell the user, and retry only after asking.

## Step 4: the table and the graph
Show a table: hook | overall score | hook score | hold rate | notes.
Then make a graph from the real numbers only. Default: a small self-contained HTML file `hook-test-<date>.html` with grouped bars per hook (overall score, hook score, hold rate), RTL, dark background, readable on a phone. Ask before writing the file.
If the tool also returned a curve over time (where attention drops), add it per hook from the real numbers. If it did not, say: "הכלי לא החזיר עקומה לאורך הזמן, רק ציונים ואחוז החזקה". Do not draw an invented curve.

## Step 5: pick
Recommend the hook with the highest overall score. Check two things before you say it:
1. If the scores are within about 5 points of each other, say it is too close to call, and give the one you prefer with a reason (clearer first second, hold rate, fits the audience).
2. If the winner has a much lower hold rate than another hook, point it out.
Also say, in one sentence: "זו תחזית של מודל, לא ביצועים אמיתיים. אחרי הפרסום משווים לצפיות האמיתיות."
Stop and wait for the user to choose.

## Step 6: save
Offer to save `hook-test-<date>.md` with the table, the pick and the reason (and the HTML graph from Step 4). Ask before writing.

## Rules
- Never invent scores, curves or views.
- Do not promise virality or income.
- Use only the user's own clips. Do not upload other people's videos.
- If the user asks for a 4th hook, ask before running (credits).
- If something fails twice, stop and explain in Hebrew what to check (connector on, plan, clip length).
