<div align="center">

```
                                ╭─────────╮
                            ╭───┤         ├───╮
                        ╭───┤   │    ◉    │   ├───╮
                        │   ╰───┤         ├───╯   │
                        │       ╰─────────╯       │
                        │    waking · dream ·     │
                        │        deep sleep        │
                        ╰───────────┬───────────────╯
                                    │
                              the fourth state
```

# 念 Nen

**a single file. one teaching a day. thirty days that never repeat the same way twice.**

</div>

<br>

> Most apps want your attention. This one just wants five minutes of it, once a day, and then it wants you to close the tab and go live your life a little more awake.

---

## What this actually is

Nen is a daily spiritual companion that lives entirely in **one HTML file**. No build step, no backend, no account, no npm install. You open it, it hands you exactly one thing to think about today, and then it gets out of your way until tomorrow.

Under the hood, every visit runs through three quiet decisions:

```
   your first visit  →  a day counter starts
          │
          ▼
   today's number % 30  →  picks one of thirty teachings, in order
          │
          ▼
   render it, remember it, wait for midnight
```

That's the whole engine. No database, no API, no tracking pixel — just a JavaScript array and `localStorage` doing the one job they're actually good at.

<br>

## The Shape of a Day

Each day unfolds in four movements, the same way every time:

| | |
|---|---|
| **静 Daily Teaching** | A short story or parable — Zen koans, Taoist parables, Osho-style witnessing teachings, and reflections drawn from the Shiva Sutra tradition — paired with one plain-language insight and two questions worth sitting with. |
| **Going Deeper** | The same idea, but dragged out of the abstract and into your actual Tuesday — traffic, unanswered texts, 3am spirals, a sunset you photographed instead of watched. |
| **Today's Practice** | One thing to *do*, not just read. Under fifteen minutes. Breath work, a Reiki gesture, ten minutes of silence — something your body can finish before your motivation runs out. |
| **The mark on the way out** | A single glyph — a kanji character or a Devanagari word — that changes with the day's theme and quietly breathes in the background while you read. |

Thirty days, then it loops. Day 31 looks like day 1 again — not because we ran out of ideas, but because most real practice *is* returning to the same handful of truths until they finally land.

<br>

## What It Feels Like to Open

There's a two-second ritual before the app even shows you anything: a scatter of points drifting in from nowhere, converging into a single glowing shape, holding for a breath, then dissolving into the day's teaching. It's built from nothing but a `<canvas>` tag and about eighty lines of math — no animation library, no video file, no external asset. It respects `prefers-reduced-motion` and simply skips itself for anyone who'd rather not wait.

```
   scattered           gathering            arrived
      · ·  ·             ·╮ ╭·                ╭───╮
    ·   ·   ·      →    ·  ◉  ·       →      │ 念 │
      ·  ·  ·             ·╰ ╯·                ╰───╯
```

<br>

## Design Notes, for the Curious

- **One file, on purpose.** Everything — markup, styles, thirty days of writing, the particle system, the theme engine — lives in a single `index.html`. Drag it onto GitHub Pages and you're done. There is no step two.
- **Light and dark aren't an afterthought.** Every color is a CSS variable, swapped wholesale by a `data-theme` attribute. First visit reads your system preference; after that, your tap wins and gets remembered.
- **The content is genuinely rotation-aware.** Your "Day 4" always shows the fourth teaching — not whatever the calendar happens to land on. Open it on your phone, your laptop, next Tuesday — the sequence holds.
- **Offline isn't a stretch goal.** Today's content gets cached to `localStorage` the moment it loads, so a dead connection just means a quieter internet, not a broken app.
- **Nothing here is trying to sell you a subscription.** No login, no notifications, no streaks that guilt you when you miss a day. If you skip a week, day 8 is still exactly where you left it.

<br>

## Running It Yourself

```bash
# that's it. that's the entire setup.
open index.html
```

**To actually deploy it:**

1. Push `index.html` to a repository, root or `/docs`, your call.
2. Repo → Settings → Pages → point it at that branch.
3. Wait about a minute. Visit the URL GitHub gives you.
4. On your phone, open it in the browser and use "Add to Home Screen" — the manifest and icon are already baked in, so it'll sit on your home screen like a real app.

<br>

## Making It Yours

All thirty days live in one array near the top of the `<script>` tag, each shaped like this:

```js
{
  symbol: "静",                  // the glyph shown behind the day's title
  symbolFont: "cjk",             // "cjk" or "deva", picks the right typeface
  tradition: "Osho · Awareness",
  title: "The Witness Behind the Mind",
  summary: "…",                  // the story itself
  insight: "…",                  // one distilled line
  deeper: "…",                   // the everyday, lived-in version of the idea
  reflections: [ "…", "…" ],     // two questions, not answers
  practice: {
    source: "Buddhism · Ānāpānasati",
    title: "Five-Minute Breath Awareness",
    duration: "5 min",
    description: "…",
    benefit: "…"
  }
}
```

Want day thirty-one? Add an entry. Want to retheme it entirely — a poetry companion, a language-learning ritual, a gratitude journal? The rendering code doesn't care what's in the box, only that the box is shaped like this one.

Every color, spacing value, and font in the app is a variable at the very top of the `<style>` block. Change the seven lines under `:root` and the whole aesthetic shifts with it — cards, shadows, the particle colors, all of it.

<br>

## A Note on What's Original Here

The Zen koans and Taoist parables are old, public, retold-a-thousand-times stories — this version's wording is its own. The Shiva Sutra material is inspired by an ancient, public-domain Sanskrit text on consciousness; every reflection, example, and "going deeper" paragraph attached to it is original writing, not a transcription of any one teacher's copyrighted commentary. If a phrase in here sounds like it's quoting something specific, it isn't trying to — it's aiming for something closer to what these ideas have meant to people for a very long time, expressed once more, plainly.

<br>

## License

Use it, fork it, rename it, strip it down and rebuild it as something else entirely. No attribution required, though it's always nice to hear what someone built with it.

<br>

---

<div align="center">

*Return tomorrow. There's always something next.*

**念**

</div>
