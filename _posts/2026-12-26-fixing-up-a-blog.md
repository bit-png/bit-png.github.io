---
layout: post
title: Fixing up a blog
author: bit-png
subtitle: Learning from the community's mistakes and making many of my own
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
beacons shining on various hilltops for people to learn. For example, sorted roughly
from brightest to dimmest:

- [Michael Currin][0] maintains a decent blog that is as beginner-friendly as one could hope,
saying that somebody with no knowledge as a software developer was able to start writing Jekyll blogs
instead of first worrying about getting Jekyll to run on their computer from scratch.
- The [Jekyll Doc Theme][1a] documentation from the "I'd Rather Be Writing blog" surprised me!
- [JekyllHub][6] has a collection of various tutorials that are probably a backdoor to sell
its own services, but at least does a decent job of maintaining them
- [GitHub itself][5] maintains a blog that is somewhat helpful for people who are looking
to install and use Jekyll with their available Pages functionality


## There is (still) no blogging silver bullet

That's the issue for most bloggers these days.

What do you want?

1. The ability to *just write some damn posts*
2. Self-ownership
3. To *not* be a software expert to use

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

## Pain points in fixing up jekyllBear

The least-worst blog template I was able to find was jekyllBear, which was built, maintained,
and [apparently abandoned(?)][7] by [knhash][8], although you can still access [the 
jekyllBear GitHub][9] to this day, if you feel like enhancing the project, or if you feel
like using the theme and replacing parts with your own changes. (As far as I can tell,
there's nothing stopping you from copying the repository, making those changes or *even
finding someone else who already has*, then making an entirely different blog that simply
takes advantage of what is already out there.)

So at least, ***if* I get this blog looking nice, I can share this with others** with minimal
extra effort. The trick is to just get the blog looking nice.

So far, my issues:

problem | priority | effort
--------|----------|--------
Adding tags to this blog | highest | done (in this fork) thanks to [jekyll-archives][10]!
Removing legacy tags that shipped with jekyllBear | high | done! (see below)
Adding "author" | medium | done! (ditto)
Per-author archives* | low | done! (ditto)
Remove that "life" section | high | medium?

\*Wouldn't you know it - jekyll-archives does *not* support creating a per-author archive, at least
not out of the box AFAICT.

## Update: Authorial intent!

Wouldn't you know it, I found instructions for adding an author to Jekyll pages - 
and automatically assembling a per-author page - [on JekyllHub][11]. 

The most helpful realization here: you don't need to add anything fancy to Jekyll to 
create a list of authors. *it just works.* Provided you tweak a configuration file,
add an "authors" section to your blog, and then create a bunch of extra per-author markdown
files, at least.

## A welcome side effect: No more tag pages

The original jekyllBear code is a little too complex, in my opinion, as far as tags go.
It's nice that you *could* have custom pages for each of them, but in practice, I believe a tag
should be self-explanatory and not require an additional write-up. So when I followed
the instructions above to create *author* pages, I dropped the lines of code for maintaining
*tag* pages.

Delightful. I've gotten more of the "good" while shedding some of the "bad."

## Tip: How to add lines between entries

If you're trying to separate multiple entries in a series from each other, you probably
want to add something like a horizontal line. But you don't want to add the line at the end or start
of *every* element, only the space between them. You might see a loop in a blog post that looks
something like this:

{% raw %}
```
   {% for post in author_posts %}
      <article class="post-card">
        ...
```

To have it insert an `<hr>` only between two elements within the list, modify it to say
something more like:

```
   {% for post in author_posts %}
      {% if forloop.index0 > 0 %}
        <hr>
      {% endif %}
      <article class="post-card">
        ...
```
{% endraw %}

(The value `forloop.index0` is the current loop's 0-based index.)

## Tip: How to show Jekyll code in a Jekyll blog

```
{{ "{%" }} raw %}
{{ "{%" }} anything %}
{{ "{%" }} endraw %}
```

Or if you want to be especially fiendish and show this off while escaping the `raw` tags
themselves...

{% raw %}
```
{{ "{%" }} raw %}
{{ "{%" }} anything %}
{{ "{%" }} endraw %}
```
{% endraw %}

(Many thanks to the [StackOverflow post][12] linked from a [blogger Hani Sarji][13] that got me
this far.)

## Miscellaneous post-publish issues

### Updated pages in _layouts aren't working?

For some reason, .md files ended up taking precedence over .html.

Instead of questioning this logic, I just renamed the files.

### jekyll-archive not working?

I don't know if I have a solution yet, but I found this recommendation from the official
Jekyll site: [enable GitHub actions][14].

### GitHub actions not building?

Another potential solution: [Switch the runtime environment to Ubuntu '22][15].
This was a hack at the time, and a release from 2022 is *quite* long in the tooth,
but at least it's an option.

[0]:  https://michaelcurrin.github.io/dev-cheatsheets/cheatsheets/jekyll/liquid/for-loops.html
[1]:  https://mullenweg.wtf/
[2]:  https://techcrunch.com/2025/01/12/wordpress-vs-wp-engine-drama-explained/
[3]:  https://techcrunch.com/2025/01/11/matt-mullenweg-deactivates-wordpress-accounts-of-contributors-planning-a-fork/
[4]:  https://techcrunch.com/2026/09/09/automattics-board-forces-ceo-matt-mullenweg-into-leave-of-absence/
[5]:  https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/creating-a-github-pages-site-with-jekyll
[6]:  https://jekyllhub.com/tutorial/2026/02/25/jekyll-tag-category-pages/
[7]:  https://knhash.in/jekyllBear
[8]:  https://knhash.in/
[9]:  https://github.com/knhash/jekyllBear/
[10]: https://github.com/jekyll/jekyll-archives/blob/master/docs/layouts.md
[11]: https://jekyllhub.com/tutorial/2026/05/26/jekyll-multi-author-blog/
[12]: https://stackoverflow.com/questions/3426182/how-to-escape-liquid-template-tags
[13]: https://hanisarji.com/zine-hs/2021/01/16/liquid-tags-jekyll/
[1a]: https://idratherbewriting.com/documentation-theme-jekyll/mydoc_conditional_logic.html
[14]: https://jekyllrb.com/docs/continuous-integration/github-actions/
[15]: https://talk.jekyllrb.com/t/building-error-on-github-actions/9471
