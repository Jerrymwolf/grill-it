# Grill It

**What can you safely repeat after reading an article?**

Give Grill It a link, a passage, or a claim. It tells you **what holds up**, **what’s uncertain**, and **why** in plain English. Ask a follow-up to go as deep as you like.

[Try it in a chat](#try-it-in-one-minute) · [Download the skill](https://github.com/Jerrymwolf/grill-it/releases/latest/download/grill-it.zip) · [Installation help](#install-it-once) · [Troubleshooting](#troubleshooting)

## Try it in one minute

You don’t need a GitHub account or any coding experience. A skill is a set of instructions your AI can reuse. You can try the full instructions in a single chat before you decide to install anything.

1. Open [Grill It as plain text](https://raw.githubusercontent.com/Jerrymwolf/grill-it/main/grill-it.txt). Select all and copy. On a phone, press and hold the text to find **Select All**. On a computer, use **Ctrl+A** then **Ctrl+C**, or **⌘A** then **⌘C** on a Mac.
2. Open a new chat in your AI app, paste the text, and send it. The AI should ask what you want to check.
3. Paste an article or try the example below. Use the copy button in the corner of the box.

```text
In May, 20 out of 100 riders reported a late bus. In June, 10 out of 100 did.
We launched an app and added extra buses in June.
This proves the app cut delays in half.
```

### What a good answer looks like

> **Bottom line** — Half as many riders reported delays. We don’t know whether the app made buses run on time.
>
> **Why** — The survey counted people who reported a delay. It never counted late buses. The extra buses could also explain why fewer riders reported a problem.
>
> **Safe to say** — Reports of delays fell after the app launched and the bus company added service.
>
> **Go deeper**
>
> 1. How could we test the app fairly?
> 2. Could the app help riders even if buses were just as late?
> 3. What would be an honest headline?

Reply **1** or ask your own question, such as “What’s the strongest case for the author?” A good answer to **1** compares routes with the same bus service and checks actual arrival times.

That’s the whole workflow. Paste the instructions again in a new chat, or install the skill once below.

## Install it once

Choose **one** route. If you use ChatGPT in a browser or don’t see a skills menu, [use the chat instructions](#try-it-in-one-minute).

| I use… | Start here |
| --- | --- |
| Claude | [Upload the ZIP](#claude) |
| Codex | [Paste one installation request](#codex) |
| Another app with skills | [Choose the file your app asks for](#other-apps) |

### Claude

1. [Download grill-it.zip](https://github.com/Jerrymwolf/grill-it/releases/latest/download/grill-it.zip). Leave it zipped in **Downloads**.
2. Open [Plugins in Claude](https://claude.ai/plugins). Choose **Add → Upload plugin**. If your sidebar says **Customize**, choose **Customize → Skills → + → Create skill → Upload a skill**.
3. Select **grill-it.zip**. Enable Grill It if asked.
4. In a new chat, type **Use Grill It to check this claim** and paste the bus example or your own article.

[Claude’s official guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) covers both menu layouts and organization settings.

### Codex

Copy this request into Codex and send it.

```text
Use $skill-installer to install the personal skill at
https://github.com/Jerrymwolf/grill-it/tree/main/grill-it
If grill-it already exists, ask before replacing it.
```

Start a new chat. Type **$grill-it** followed by the article link or text. If it doesn’t appear, restart Codex and check the [official guide](https://learn.chatgpt.com/docs/build-skills).

### Other apps

Grill It uses the [Agent Skills standard](https://agentskills.io/specification). Your app decides which formats it accepts. Start with [grill-it.zip](https://github.com/Jerrymwolf/grill-it/releases/latest/download/grill-it.zip).

| The app asks for… | What to give it |
| --- | --- |
| A ZIP file | The downloaded **grill-it.zip**, unopened |
| A skill folder | Unzip the file and choose the **grill-it** folder that contains **SKILL.md** |
| A Markdown file | Unzip the file and select **SKILL.md** inside that folder |
| Instructions | Copy [the plain text](https://raw.githubusercontent.com/Jerrymwolf/grill-it/main/grill-it.txt) into the instructions box |

**Check your setup.** In a fresh chat, ask the app to use Grill It on the bus example. Look for two points. The survey measured reports, and an increase in bus service offers another explanation. The wording will vary.

## What should I ask?

| If you’re reading… | Try asking… |
| --- | --- |
| A news story | Does the headline match what the reporting shows? |
| A study | Who did they study, and does that include people like me? |
| A policy proposal | Who benefits, who pays, and what could go wrong? |
| A viral post | Do these three sources all trace back to one person? |
| Your own draft | Which sentence claims more than my evidence supports? |

## Troubleshooting

- **The upload failed.** Check the filename. Use [grill-it.zip](https://github.com/Jerrymwolf/grill-it/releases/latest/download/grill-it.zip). GitHub’s green **Code** button downloads the whole repository with an extra folder. If your browser automatically unzipped the download, compress the **grill-it** folder again.
- **There’s no upload button.** Your app or organization may restrict skills. If permitted, [try the chat version](#try-it-in-one-minute).
- **The AI can’t open my article.** Paste a passage you’re allowed to share. Ask “What can you tell from this passage alone?” Keep confidential information out of the chat.
- **I only got a summary.** Ask “Use Grill It. Which claim has the weakest support, if any? Show me the evidence.”
- **I don’t see sources.** Ask which sources the AI actually opened. An AI without browsing can check the reasoning in your text but can’t independently verify outside facts.

## How much should I trust it?

**Unproven** means the evidence falls short. **False** means reliable evidence contradicts the claim. Grill It can also conclude that an argument holds up. It checks whether the author already answered the strongest objection.

AI can miss context or cite a source incorrectly. Open the cited passage before relying on a consequential claim. Your AI app handles your text and any searches. The [skill](grill-it/SKILL.md) contains instructions and a [license](LICENSE). There’s no program to run or separate account to create.

## Share Grill It

Send someone **[github.com/Jerrymwolf/grill-it](https://github.com/Jerrymwolf/grill-it)**. The [MIT license](LICENSE) lets you use, change, and redistribute Grill It. Include the copyright and license notice when sharing copies.
