---
layout: post
title: Fixing up a blog
subtitle: Learning from the community's mistakes
description: Trying to find where everybody else has gone wrong, so I can go right
date: 2026-12-26 12:00:10
tags:
- meta
- jekyll
---

The first thing I thought about Jekyll was that the blog software had been largely abandoned,
mostly because it sure does seem like there aren't any good themes for it out anymore.

The more I look at it, I see something that's kept up decently well, but the state of 
documentation for it still feels decentralized and incomplete. But at least there are a few
beacons shining on various hilltops for people to learn. For example, [Michael Currin][0]
maintains a decent blog that is as beginner-friendly as one could hope, saying that somebody
with no knowledge as a software developer was able to start writing Jekyll blogs instead of
first worrying about getting Jekyll to run on their computer from scratch.

That's the issue for most bloggers these days.

What do you want?

1. A complete user interface
2. Self-ownership
3. To *not* be a software expert

Choose two. If you're lucky.

GitHub Pages allows you to be #1 and #2 if you can find a good-enough Jekyll template (good luck!).

WordPress allows #1 and #3, although WordPress (founder Matt Mullenweg)
has [oh][1] [so][2] [many][3] [skeletons][4] in its own closet that your head
would spin if you looked into them all at once.

And I don't think you can have the #2 and #3 at the same time unless you have some money
to hand to a friend. Maybe they'll set up Ghost for you. Maybe they'll do what I'm trying
to do here, and provide an out-of-the-box blogging interface for you. But I haven't seen a
simple user interface yet.

- GitHub pages, while technically hackable, isn't a great solution. I don't foresee anybody
having a *good* time putzing around with plain-text .md files in folders, and hoping things
get built after they were uploaded.
- Other options, like Bear Blog, require some kind of SSH connection. SSH is magical,
to be sure, but it's not beginner-friendly.

[0]: https://michaelcurrin.github.io/dev-cheatsheets/cheatsheets/jekyll/liquid/for-loops.html
[1]: https://mullenweg.wtf/
[2]: https://techcrunch.com/2025/01/12/wordpress-vs-wp-engine-drama-explained/
[3]: https://techcrunch.com/2025/01/11/matt-mullenweg-deactivates-wordpress-accounts-of-contributors-planning-a-fork/
[4]: https://techcrunch.com/2026/09/09/automattics-board-forces-ceo-matt-mullenweg-into-leave-of-absence/
