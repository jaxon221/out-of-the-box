# I built a Codex skill to explore an idea before committing to it

What happens when the first idea in a brainstorm takes up the entire meeting?

I built **Out of the Box** to see what I might be missing before I commit to a design. Here’s a fictional example. A concert promoter’s team has a prototype that generates twenty ideas from a brief. They describe their goal to Codex.

> `$out-of-the-box` I want to build an AI brainstorming tool that helps teams come up with more creative ideas.

Codex starts by looking at how people already brainstorm. [Crazy 8’s](https://designsprintkit.withgoogle.com/methodology/phase3-sketch/crazy-8s) changes the pace. [Miro’s private mode](https://help.miro.com/hc/en-us/articles/9794413310482-Private-mode) changes when you see other people’s ideas. [1-2-4-All](https://www.liberatingstructures.com/1-2-4-all) changes who hears your idea first.

The team is drawn to private notes. One organizer explains why.

> Last week we asked how to get first-timers to our next show. Our creative director said, “Let’s shoot a short video.” We spent the next hour deciding how to shoot it.

An AI that speaks first could do exactly what the director did.

That changes the opening two minutes. Everyone reads the same brief and writes in silence. Then all the ideas appear together. AI can group similar pitches afterward, as long as a lone suggestion like “Play a pop-up gig” stays visible.

Now the team can choose how to run it. They meet every week in one room, with phones and a shared screen. A simple form would work for a trial. For the weekly version, the host opens a web room, everyone scans a QR code, and the host reveals all the notes at once. No install, no accounts.

> We started by building an AI that could generate more ideas.
>
> **We ended up designing two minutes of silence.**

[See the four cards and the full conversation on GitHub](https://github.com/jaxon221/out-of-the-box)

To try it, paste this into Codex.

```text
$skill-installer install https://github.com/jaxon221/out-of-the-box/tree/main/skills/out-of-the-box
```

Start a new chat and type `$out-of-the-box` followed by an idea you’re still figuring out.

**What possibility did it surface that you hadn’t considered?** I’d also love to hear where it jumped to a conclusion. Reply here or [open an issue](https://github.com/jaxon221/out-of-the-box/issues/new?template=feedback.md). Please leave out client details.

I built the skill with Codex and used AI to help draft this post.
