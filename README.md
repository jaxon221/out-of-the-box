# Out of the Box

**A Codex skill for the moment before you start building.** Bring a rough idea. Codex looks for ways other fields handle a similar problem, then asks one question at a time about the person who will use what you make.

[Install](#install) · [Try an example](#try-it) · [Read the skill](skills/out-of-the-box/SKILL.md) · [Share feedback](https://github.com/jaxon221/out-of-the-box/issues/new?template=feedback.md)

<p>
  <img src="docs/01-out-of-the-box.png" width="48%" alt="Out of the Box. Should a pottery teacher reshoot a video or label the tool rack?">
  <img src="docs/02-explore.png" width="48%" alt="Two approaches. A repair shop uses tool outlines. A cafeteria collects trays in one place.">
</p>

## Install

Review the [instructions](skills/out-of-the-box/SKILL.md) first. Then paste this line into a **Codex chat**.

```text
$skill-installer install https://github.com/jaxon221/out-of-the-box/tree/main/skills/out-of-the-box
```

Start a new chat after installation. If the skill does not appear, restart Codex. See [Codex skill setup](https://developers.openai.com/codex/skills/) for details.

## Try it

Type `$out-of-the-box` followed by one thing you are considering. You can start with a half-formed idea, a repeated frustration, or a decision you are about to make.

```text
$out-of-the-box I want to reshoot the cleanup video for my pottery class. Students keep asking me where to put things. Help me think it through.
```

Answer the first question in your own words. A detail about what someone did last time is enough. If you have no real example, say so. Codex can walk through a hypothetical situation and mark the assumptions. To wrap up early, say “Stop here and give me one thing I can test.”

## How it works

1. **Diverge.** Codex looks for at least two different ways to tackle the problem outside your usual field. It checks what each would change, who would do the work, and whether you need to build anything at all. It should link to verifiable examples and label conjecture.
2. **Converge.** It asks one open question, waits, and uses your answer to challenge the most uncertain assumption. If seeing solutions could bias your memory, it asks about the last real incident before revealing the comparisons.
3. **Test a decision.** When the next step is clear, it stops. You get a small comparison, an observable outcome, and a reason to change your mind.

The skill replies in your language. It works independently, with no scripts or other skills required at runtime. It does not run the test, contact participants, or start coding.

## A conversation in practice

This is a fictional example. The comparisons are hypotheses, not research findings.

> **Codex** — What was the student holding when they asked for help?
>
> **Teacher** — A clean scraper. They were standing right in front of the rack but couldn't tell where it went.

That detail shifts the question from remembering the steps to finding a place for one tool. A **repair shop** might put tool outlines on a board so each person can match the shape. A **cafeteria** might accept a whole tray and leave the sorting to one person.

> **Codex** — What happened after the student handed you the scraper?
>
> **Teacher** — I was packing up the class's work. I stayed late to put away a whole table of tools.

A return tray might leave the teacher with the same problem. Try paper outlines first. Show the same video to two similar beginner classes and put outlines on just one rack. Compare misplaced tools and how many tools the teacher has to put away afterward. If students ask fewer questions but leave more tools in the wrong place, revise the labels.

<p>
  <img src="docs/03-focus.png" width="48%" alt="The teacher's follow-up reveals extra sorting work. Try paper outlines in one class and compare the results.">
  <img src="docs/04-try-it.png" width="48%" alt="Open the repository, install the skill in Codex, start a new chat and share an idea with $out-of-the-box.">
</p>

## What changed?

[Leave a field note](https://github.com/jaxon221/out-of-the-box/issues/new?template=feedback.md) about **one question that changed what you did next**. If nothing changed, where did the conversation lose you? One sentence is plenty. Issues are public, so please leave out names and confidential details.
