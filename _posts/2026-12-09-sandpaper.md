---
layout: post
title: "Sandpaper: small fixes for the rough spots on websites"
date: 2026-12-09 09:30:00 +0530
categories: [utilities]
permalink: /utilities/sandpaper/
excerpt: "A Chrome extension of small community-made tweaks, each one smoothing a single annoyance on a single site. It started with GitHub's merge conflict editor."
---

GitHub's web conflict editor confuses me every time. Above each conflict sit three links:
**Accept current change**, **Accept incoming change** and **Accept both changes**. None of them
tells you which lines it will keep, so I would read the markers, work out which side was which,
click, and check the result.

So I built a fix. Hover a link and the lines it keeps turn green, the lines it removes turn red,
before you click:

![GitHub's conflict editor with the mouse over Accept current change: the head branch's greeting is tinted green and the base branch's greeting is tinted red and struck through]({{ "/assets/images/sandpaper/conflict-hover.gif" | relative_url }})

## When both sides look the same

The second rough spot came from the same page. Sometimes both sides of a conflict are nearly
identical: three long lines on each side that differ by a word or a number, often past the right
edge of the screen. You end up reading every line twice to find the difference.

![A conflict whose two sides look almost the same: a greeting and three long delivery notes on each side]({{ "/assets/images/sandpaper/conflict-diff-before.png" | relative_url }})

The fix adds a **Show differences** link beside the Accept links. Click it and the lines that
match on both sides fade, the lines that differ get a mark at their left edge, and only the words
that changed are highlighted. A note beside the link says how many lines differ:

![The same conflict after clicking Show differences: matching lines are faded, and only head, email and 200 on one side, and base, text and 150 on the other, are highlighted, with 3 of 7 lines differ beside the link]({{ "/assets/images/sandpaper/conflict-diff-after.png" | relative_url }})

Click again and everything goes back to normal. Neither tweak ever picks a side or edits the
file; they only highlight. This one is coming in the next version.

## One extension, many small fixes

Instead of a separate extension for each annoyance, these live together in
[Sandpaper](https://and.github.io/sandpaper-extension/). Each tweak smooths one rough spot on one
site. Besides GitHub, it has two for IRCTC, the Indian Railways booking site: one remembers
whether you chose Hindi or English, so the language pop-up stops coming back on every visit,
and one shrinks the tall pinned header while you scroll.

A few rules every tweak follows:

- It collects nothing and sends nothing anywhere. It runs only in your browser, on the site it
  fixes.
- Every tweak has its own switch on the settings page, so you can turn off anything that gets in
  your way.
- An automated check opens the real pages regularly and flags a tweak when a site changes and
  breaks it. When a site fixes the problem itself, the tweak retires.

## Try it

Sandpaper is free and open source under the MIT licence.

- **Install:** add it to Chrome from the
  [Chrome Web Store](https://chromewebstore.google.com/detail/sandpaper/cfemhneajiookgfedbcmelohbfdpgnjg).
  You can also download the latest release from
  [GitHub](https://github.com/and/sandpaper-extension/releases/latest) and load it yourself.
- **See every tweak, before and after:** the
  [Sandpaper gallery](https://and.github.io/sandpaper-extension/).

## Your rough spot could be next

If a website trips you up in the same small way every day,
[tell me about it](https://github.com/and/sandpaper-extension/issues/new?template=rough-spot.yml).
No code needed: say which page, what gets in your way, and add a screenshot. If you would rather
build the fix yourself, the
[contributing guide](https://github.com/and/sandpaper-extension/blob/main/CONTRIBUTING.md)
walks you through it, and an automated checker tells you what your pull request is missing.
