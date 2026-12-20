# Grill It

**Upload or paste a news article, a research paper, or your own writing into your AI chat. Ask Grill It to fact-check the claims.**

Grill It picks out the main factual claims, checks them against available evidence, and explains what holds up, what’s wrong, and what it couldn’t verify. If you’re reviewing your own draft, it can also flag where your wording goes beyond the evidence and suggest a more accurate sentence.

[**Try it without installing**](#try-it-in-one-minute) · [**Download the skill**](https://github.com/Jerrymwolf/grill-it/releases/latest/download/grill-it.zip) · [Installation guide](#install-it-once)

## Try it in one minute

1. **Set up Grill It.** If you haven’t installed it, copy [these instructions](https://raw.githubusercontent.com/Jerrymwolf/grill-it/main/grill-it.txt) into a new AI chat and send them. No GitHub account or coding required.
2. **Add the material you want checked.** Use the **+** or paperclip button in your chat to attach a PDF or document. You can also paste a link, the full text, a social media post, or a single claim. If the text is already in the chat, skip this step.
3. **Send this request.** You don’t have to pick out the claims yourself.

```text
Use Grill It to fact-check this text. Does the evidence support the main conclusion?
For each main factual claim, give me a short verdict in plain English.
Show me where each claim appears and link the original evidence you checked.
Separate opinion from fact. Flag anything you couldn't read or verify.
Suggest more accurate wording for any overstatement. End with what I can safely repeat.
```

**Reading a file and verifying its claims are separate steps.** For an independent fact-check, use an AI agent that can open outside sources. With only the text you provide, it can still check the math, the reasoning, and whether the conclusions follow from the evidence presented.

## What a fact-check looks like

Want to try it without a file? Send this sample claim or [check your own](#check-your-own-claim).

```text
Check this claim: “AI makes software developers 55% more productive.”

Trace the number to the original study. What did it actually measure?
Look for independent evidence that could change the verdict.
Link the exact passages you checked. Tell me what you couldn't verify.
Keep it brief. What can I safely repeat?
```

The prompt deliberately broadens a real finding. [GitHub reported a 55% speedup on a coding task](https://blog.github.com/news-insights/research/research-quantifying-github-copilots-impact-on-developer-productivity-and-happiness/). Can a manager use that number to forecast a team’s output?

> **Bottom line — Unproven as stated.** The 55% figure describes time saved on one assignment. It doesn’t tell you how much more work a software team can deliver.
>
> **Why** — In a [GitHub Copilot experiment, page 5](https://arxiv.org/pdf/2302.06590#page=5), developers built a web server. Among those who finished, the group with Copilot averaged 71 minutes versus 161 without it. That’s about 56% less time.
>
> In [METR’s early 2025 study](https://arxiv.org/abs/2507.09089), 16 experienced developers worked on 246 tasks in projects they knew well. Tasks took 19% longer on average when AI was allowed.
>
> **Safe to say** — Developers with Copilot finished one exercise faster on average. Neither study gives a reliable percentage for your team.

**Go deeper** — Ask the agent any follow-up. If it offers numbered questions like these, reply with a number.

1. How can both studies be right?
2. Does saving 56% of the time mean producing 56% more work?
3. What would we have to measure before budgeting for a productivity gain?

<details>
<summary><strong>Check the answer yourself</strong> · source passages, arithmetic, and a later update</summary>

- **Trace the number.** In the [original paper](https://arxiv.org/pdf/2302.06590#page=5), search for **71.17**. GitHub’s post and the paper describe the same experiment. The time comparison includes only developers who finished. The two groups averaged 160.89 and 71.17 minutes. The difference was 89.72 minutes, or **55.8%** of the time the group without Copilot took.
- **Compare the work.** In [METR’s study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), search for **246**. Maintaining familiar software involves different work from building the same small server from scratch. The studies also used different tools. Averaging the two percentages would give a misleading answer.
- **Check for updates.** In [February 2026](https://metr.org/blog/2026-02-24-uplift-update/), METR reported signs of speedups in a later experiment. Some developers declined to participate because they didn’t want to work without AI. METR warned that this made the new estimate unreliable. Treat the earlier slowdown as a finding about that specific setting.

</details>

## Check your own claim

Copy the exact wording, including words like *may*, *all*, and *since 2020*. Include a link to the source if you have one. Replace the brackets below.

```text
Use Grill It to check “[exact claim]” from [link or excerpt].
What holds up? What goes too far? Show me the strongest evidence
on each side and flag anything you couldn’t check.
```

## How to read the verdict

| Verdict | What the evidence lets you say |
| --- | --- |
| **Supported** | The evidence backs the claim as written, including who, when, and how much. |
| **Mixed** | One part holds up and another needs a qualification. Ask which is which. |
| **Unproven** | The evidence leaves the question open. The claim could still be true. |
| **False** | Reliable evidence directly contradicts the claim. Ask to see the contradiction. |

**Couldn’t verify** means the agent hit a limit, such as a missing table or a paywall. With an opinion piece, ask which facts support the author’s judgment.

Before passing a claim along, **open the decisive citation**. Does the passage support the exact words you plan to repeat? If several articles cite the same study, you still have one study.

## Install it once

A skill is a set of instructions your AI agent can reuse in new chats. Pick your app below. If you prefer to paste the instructions, [the chat version](#try-it-in-one-minute) works without installation.

<details>
<summary><strong>Claude</strong> · upload the ZIP</summary>

1. [Download grill-it.zip](https://github.com/Jerrymwolf/grill-it/releases/latest/download/grill-it.zip). Leave it zipped in **Downloads**.
2. Open [Plugins in Claude](https://claude.ai/plugins). Choose **Add → Upload plugin**. If you see **Customize**, choose **Customize → Skills → + → Create skill → Upload a skill**.
3. Select **grill-it.zip**. Check that Grill It is enabled.
4. Open a new chat, attach your file, and send the [fact-check request](#try-it-in-one-minute).

[Claude’s official guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) covers both menu layouts and organization settings.

</details>

<details>
<summary><strong>Codex</strong> · paste one installation request</summary>

Copy this request into Codex and send it.

```text
Use $skill-installer to install the skill at
https://github.com/Jerrymwolf/grill-it/tree/main/grill-it
If grill-it already exists, ask before replacing it.
```

Start a new chat. Type **$grill-it** and provide the file, link, or text. If the skill doesn’t appear in the picker, restart Codex and check the [official guide](https://learn.chatgpt.com/docs/build-skills).

</details>

<details>
<summary><strong>Other AI apps</strong> · choose the format your app accepts</summary>

Grill It uses the [Agent Skills standard](https://agentskills.io/specification). Start with [grill-it.zip](https://github.com/Jerrymwolf/grill-it/releases/latest/download/grill-it.zip).

| Your app asks for | What to select |
| --- | --- |
| A ZIP file | The downloaded **grill-it.zip**, unopened |
| A skill folder | Unzip it and choose the **grill-it** folder containing **SKILL.md** |
| A Markdown file | Unzip it and select **SKILL.md** inside that folder |
| Instructions | Copy [the plain text](https://raw.githubusercontent.com/Jerrymwolf/grill-it/main/grill-it.txt) into the instructions box |

</details>

## Troubleshooting

- **How do I copy all the text?** On a phone, press and hold, then choose **Select All → Copy**. Use **Ctrl+A** then **Ctrl+C** on Windows or **⌘A** then **⌘C** on a Mac.
- **The skill ZIP won’t upload.** Use [grill-it.zip](https://github.com/Jerrymwolf/grill-it/releases/latest/download/grill-it.zip). GitHub’s green **Code** button adds an extra folder. If your browser unzipped the download, compress the **grill-it** folder again.
- **The chat can’t read my attachment or open the link.** Paste a passage you’re allowed to share. Ask “What does this passage establish on its own?” Keep confidential information out of the chat.
- **I got a summary without evidence.** Ask “Which original sources did you open? Show me the passage that decides the verdict.” If the agent cannot do that, treat its answer as unverified.

Grill It runs in your chosen AI app. That app handles the text and searches. You can [inspect the complete instructions](grill-it/SKILL.md) or [share this guide](https://github.com/Jerrymwolf/grill-it). The [MIT license](LICENSE) permits reuse and redistribution with the copyright and license notice.
