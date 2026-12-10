#wiki #publictxt #knowledge-management #pkm 

## Your notes keep the conclusions, not the route

I had a long winding chat with an LLM recently. It held a whole line of reasoning: this idea led to that one, which sent me to a third. I exported to notes, but there were bits of context in the original chat that belonged somewhere, and importantly, deserved to be in view as I traversed the descendant notes.

That points to a gap in most note tools. Wikis, vaults and the web keep the pages and the links between them, but they lose the **path**. A link says two things connect. It doesn't say why the connection mattered on this particular journey.

## A trail is just a note

I'm building an [Obsidian WikiTrails Plugin](../../wiki/Projects/WikiTrails/Obsidian%20WikiTrails%20Plugin.md), for recording those paths and keeping the trail in view

. A trail is an ordinary Markdown note. Each top-level bullet that starts with a link is a stop, and the writing around the stops says why one led to the next:

```markdown
- [[conversation-trails]] - Start here. Chat logs kept reasoning that my notes lost.
- the discussion turned to prior art
- [[As We May Think]] - Bush named this in 1945: the Memex's associative trails.
```

Without the "why", a trail is a playlist. With it, it's an argument.

But that's all it is: a page that links to things. You can write one today with no plugin, and I'm not sure the plugin adds anything. So here is what I think it could add, and what it would have to prove.

## Why the trail should stay on screen

Click a link in a trail note and you're in another note. The trail is gone, and so is your place in it and the reason you came here. A note can't stay visible while you leave it.

So the plugin keeps the trail in a sidebar. It shows the whole trail as a timeline with a "you are here" marker, and the sentence that sent you to this page. Previous and next buttons walk you along it, through the notes and the writing between them, in the order the author meant.

The trail note is the map you write. The sidebar is the map you read from.

The fair test is to pin the trail note in a split pane and see what you miss. If you miss nothing, the plugin isn't worth having.

## Naming trails

Every trail has a name, which is just its note's title. That sounds minor, but a name makes a trail something you can choose between, cite and send to someone: "Read *How I got to wiki trails*."

## Forks in the path

Here is the part I find most promising, and I haven't built it yet.

Suppose you and I both walk through the same page. You go on to *Federated Wiki*. I go on to *Evergreen notes*. These are two named trails with a shared start, and the page where they part is a fork in the path.

No single note can show you that. Each trail only knows its own route. But the plugin can read the whole vault, so on that page the sidebar could say:

> **How I got to wiki trails** goes on to *Federated Wiki*.
> **Notes that last** goes on to *Evergreen notes*.
> **Memex, a short history** ends here.

You'd pick a route by name, or read each one's reason for turning that way. A fork needs no new format, because each branch is a plain, linear note. The fork appears wherever trails that share a page leave it in different directions.

That is something a pinned note can't imitate. It's also why I think many small trails crossing the same pages might be worth more than one big one.

## Where it stands

The sidebar and the walk buttons are built. Forks in the path are only an idea so far. Everything is an early draft, and I'll find out by using it. If I don't reach for it every week, the convention alone is enough.

*Pages hold conclusions. Trails hold the reasoning between them.*



