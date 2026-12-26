# Out of the Box

**A Codex skill for exploring an idea before you build it.** Start with one sentence. Codex researches real examples, shows you other ways to approach the problem, and follows your lead. First you work out what someone should experience. Then you choose an architecture that fits.

[Try it](#try-it) · [Read the skill](skills/out-of-the-box/SKILL.md) · [Community post](docs/community-post.md) · [Share feedback](https://github.com/jaxon221/out-of-the-box/issues/new?template=feedback.md)

## Try it

Paste this into a Codex chat to install the skill.

```text
$skill-installer install https://github.com/jaxon221/out-of-the-box/tree/main/skills/out-of-the-box
```

Start a new chat with your own idea or try the prompt below.

```text
$out-of-the-box I want to build an AI brainstorming tool that helps teams come up with more creative ideas.
```

Give Codex web access to check sources, or ask it to stay offline and label unverified ideas. It replies in your language. You can stop at the first round of ideas or keep going until you know what to build.

## One brainstorm, three ways to start

The conversation is fictional. The three brainstorming methods are real.

<p>
  <img src="docs/01-out-of-the-box.png" width="48%" alt="A team asks Codex for an AI brainstorming tool that helps them come up with more creative ideas.">
  <img src="docs/02-explore.png" width="48%" alt="Try faster sketches, private notes, or small groups. What if the first idea crowds out the rest?">
</p>

**You** — I want to build an AI brainstorming tool that helps teams come up with more creative ideas. I work with a concert promoter. Our first prototype generates twenty suggestions as soon as we enter a brief.

**Codex** — Your prototype changes how many ideas the team starts with. I found three ways to change how those ideas take shape.

| What people already do | What your tool could try |
| --- | --- |
| [Google’s Crazy 8’s](https://designsprintkit.withgoogle.com/methodology/phase3-sketch/crazy-8s) gives each person eight minutes to sketch eight distinct ideas. | Run short rounds. Each time, ask for a different approach to the same brief. |
| [Miro’s private mode](https://help.miro.com/hc/en-us/articles/9794413310482-Private-mode) hides sticky notes until the group is ready to reveal them. | Give everyone time to write down a first thought before seeing anyone else’s. |
| [1-2-4-All](https://www.liberatingstructures.com/1-2-4-all) moves from individual reflection to pairs, groups of four and the whole room. | Give a rough idea a chance to grow with one other person before a group discussion. |

AI could also introduce a constraint like “What if you had no ad budget?” or speak from the perspective of someone who has never been to a show. There’s another possibility worth checking. What if the first idea is crowding out the rest?

**You** — That sounds familiar. Once our creative director speaks, everyone starts pitching variations on the same thing.

## First decision · What should the team experience?

**Codex** — How did your last brainstorm start?

**You** — The brief was “How do we get first-timers to our next show?” Our director said, “Let’s shoot a short video.” We spent the next hour deciding how to shoot it.

**Codex** — Even a great suggestion from AI could take over the room the same way. Try putting just the brief on screen. Give everyone, including the director, two quiet minutes to write privately. Reveal every idea together. What would you want AI to do at that point?

**You** — Group related ideas so we can talk about them. Keep the odd ones visible, too.

**Codex** — Then show every original note first. Three video pitches might sit together, while “Bring a friend for free” and “Play a pop-up gig” each get their own space. You can test this with folded paper. See how many different ways of reaching first-timers the team considers before choosing one.

## Second decision · Which architecture fits the room?

**You** — That’s the flow I want. We meet in one room with a big screen. Everyone has a phone, and nobody wants to install anything.

**Codex** — For one trial, use a form and project the responses after two minutes. The host can group them by hand. If you already have a whiteboard with private notes, try that too. A temporary web room takes more work to build, but it could handle the timer, the reveal and the handoff to AI without an install.

**You** — We run this every week. Let’s use the web room. I want people to scan a code and start writing.

**Codex** — The host displays the brief and a QR code. Each person scans it to join in a phone browser without signing up. The server holds the notes until the host reveals them after two minutes. The screen shows every note immediately. AI suggests groups afterward, so even if it’s slow or wrong, the team can still discuss the full set.

<p>
  <img src="docs/03-focus.png" width="48%" alt="The director’s short video pitch took over the last meeting. This time everyone writes privately for two minutes before sharing ideas together.">
  <img src="docs/04-try-it.png" width="48%" alt="Phones join a temporary web room. The host reveals the notes on one screen, then AI groups them. The closing line describes designing two minutes of silence.">
</p>

> We started by building an AI that could generate more ideas.
>
> **We ended up designing two minutes of silence.**

## Bring your own idea

A rough idea, two competing options or a recurring frustration are all enough to start. When a new detail changes the problem, Codex can reopen the search. It asks one question at a time when the answer matters. Some turns need no questions at all.

[What did you see differently?](https://github.com/jaxon221/out-of-the-box/issues/new?template=feedback.md) A sentence about a new possibility, a decision you kept or a moment Codex jumped ahead is plenty. Issues are public. Please omit private details.
