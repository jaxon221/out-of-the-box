# Out of the Box

**A Codex skill for the moment you have an idea and want to see where it could go.** Give it one sentence. It researches how people already approach the problem, shows you other directions, and follows your reaction. Once you know what someone should experience, it helps you choose how to make that work.

[Try it](#try-it) · [Read the skill](skills/out-of-the-box/SKILL.md) · [Community post](docs/community-post.md) · [Share feedback](https://github.com/jaxon221/out-of-the-box/issues/new?template=feedback.md)

<p>
  <img src="docs/01-out-of-the-box.png" width="48%" alt="Out of the Box. An idea for an app that helps people think better opens into several possible directions.">
  <img src="docs/02-explore.png" width="48%" alt="Three starting points from research. Examine evidence, map a disagreement, or compare forecasts.">
</p>

## Try it

Paste this into a Codex chat to install the skill.

```text
$skill-installer install https://github.com/jaxon221/out-of-the-box/tree/main/skills/out-of-the-box
```

Start a fresh chat. Give it a rough idea, a decision between two options, or something that keeps going wrong.

```text
$out-of-the-box I want to build an app that helps people think better.
```

Web access lets Codex check examples and link to them. If you prefer to keep the discussion offline, say so. It will work with what you share and label ideas it cannot verify. The conversation follows your language.

## Where one sentence can lead

The conversation below is fictional. The sources are real. The product ideas are possibilities you could explore.

**You** — I want to build an app that helps people think better.

**Codex** — I found three quite different things people mean by “think better.” Each suggests a different first screen.

| What I found | What someone could do in your app |
| --- | --- |
| [Project Zero’s See, Think, Wonder](https://pz.harvard.edu/resources/see-think-wonder) separates observation from interpretation. | Mark what a chart actually shows before explaining why it changed. |
| [Kialo Edu](https://support.kialo-edu.com/en/hc/tips-for-students/) connects each argument to the claim it supports or challenges. | Pin a disagreement to one sentence in a proposal so the team can see where opinions split. |
| [Metaculus](https://www.metaculus.com/faq/) lets forecasters compare predictions under two possible conditions. | Write down what you expect if you take a job and if you turn it down. Later, check the path you took. |

There’s a wrinkle in the team idea. [Kialo reports duplicate arguments in fast group discussions](https://support.kialo-edu.com/en/hc/using-kialo-with-large-groups-of-students/). One design worth exploring is letting people strengthen an existing point before adding a new one.

**You** — The prediction idea is close. I edit videos. I keep quoting two days for jobs that take four.

**Codex** — That gives us a moment to work with, just before you send a quote. I looked into how people estimate unfamiliar projects. [One forecasting method](https://www.gov.uk/government/publications/optimism-bias-and-contingency-at-homes-england/optimism-bias-and-contingency-at-homes-england-accessible-version) starts with actual results from similar jobs. You could put past editing times beside the new estimate. Another possibility is to flag what might change the scope, like an extra round of revisions. What do you have in front of you when you write a quote?

**You** — A private spreadsheet with the estimates and actual hours. I’d like to see three similar edits beside the number I’m about to send.

**Codex** — Keep the client’s quote clean. In your private sheet, pick three comparable edits and show their actual hours beside your estimate. You can revise the number or keep it. The first thing to learn is whether the comparison catches work you forgot to include.

**You** — That’s the experience I want. How would you build it?

**Codex** — Start with a lookup in the existing sheet and choose the three jobs yourself. Automatic matching saves a step, but it needs consistent labels for footage length and revision rounds. Try the manual version on your next few quotes. Track whether you use it, what changes, and how close the estimates come to the final hours. If finding matches is the part you skip, automate that next.

<p>
  <img src="docs/03-focus.png" width="48%" alt="An editor who underestimates jobs wants to compare actual hours from similar edits before sending a quote.">
  <img src="docs/04-try-it.png" width="48%" alt="Compare a manual lookup in the editor’s sheet with automatic matching. Scan the code to try the skill.">
</p>

## What to expect

- **Research first.** Codex checks comparable products, first-hand accounts and other approaches. It separates what a source supports from what it proposes.
- **Room to explore.** Bring A and B and it will look for C through G or more where they make sense. Your own idea can still win. New information can reopen the search.
- **A conversation that follows your lead.** You can react in a sentence. Codex asks one question at a time only when your answer would change the next step. Some turns need no question at all.
- **Two decisions, in order.** First settle what someone should be able to do. Then weigh the architecture, cost and tradeoffs. If a constraint changes the experience, revisit it.

You can stop at ideas, ask for a recommendation, or go all the way to architecture. The skill works on its own. Building, testing in the real world and contacting people are separate decisions.

## What changed for you?

[Leave a short note](https://github.com/jaxon221/out-of-the-box/issues/new?template=feedback.md) about a possibility you hadn’t considered, something you chose to keep, or a moment Codex jumped to a conclusion. Issues are public. Leave out private details.
