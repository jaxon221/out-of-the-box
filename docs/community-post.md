# I built a Codex skill for the moment when an idea is still vague

When I type “I want to build an app that helps people think better,” it’s surprisingly easy to end up discussing screens and databases before I know what “better” means.

I made **Out of the Box** to give myself more to react to. It starts by looking at real products, people’s experiences and other ways of approaching the problem. It brings back sources and a few directions I might have missed.

Here’s a fictional run with that prompt. The examples are real, and the app ideas are my take on them.

[Project Zero](https://pz.harvard.edu/resources/see-think-wonder) suggests a tool for separating what you see from what you assume. [Kialo](https://support.kialo-edu.com/en/hc/tips-for-students/) suggests mapping a disagreement. [Metaculus](https://www.metaculus.com/faq/) opens up a third possibility, comparing predictions under different conditions.

Then the person adds one detail.

> I edit videos. I keep quoting two days for jobs that take four.

Now there’s a reason to look at how people estimate work. A [method for forecasting projects](https://www.gov.uk/government/publications/optimism-bias-and-contingency-at-homes-england/optimism-bias-and-contingency-at-homes-england-accessible-version) gives us something concrete to try. What if the editor saw the hours from three similar jobs just before sending a quote?

The editor already tracks those hours in a private spreadsheet. Once they decide they want that comparison, we can talk about whether to pick the jobs by hand or build something to match them automatically.

That’s the part I care about. The conversation can go somewhere neither of us could have picked from the first sentence.

[See the four cards and the full conversation on GitHub](https://github.com/jaxon221/out-of-the-box)

To try it, paste this into Codex.

```text
$skill-installer install https://github.com/jaxon221/out-of-the-box/tree/main/skills/out-of-the-box
```

Then start a new chat with an idea of your own, or try this one.

```text
$out-of-the-box I want to build an app that helps people think better.
```

**What did it put on the table that you hadn’t considered?** I’d also like to hear if it missed your point or pushed you toward a solution too soon. A sentence here or in a [GitHub issue](https://github.com/jaxon221/out-of-the-box/issues/new?template=feedback.md) is enough. Please leave out client details.

I built this with Codex and used AI to help draft this post.
