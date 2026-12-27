---
layout: post
title: Adding tags to a Jekyll theme that's missing them
author: bit-png
subtitle: 
date: 2026-12-26 12:00:00
tags:
- meta
- jekyll
---

I wanted to use a Jekyll blog to, first and foremost, avoid having to think about the layout of the blog.
My hope was that I could just start blogging in nothing but Markdown and that'd be that.
But since Jekyll is extremely open-ended and there is no "best" theme, I've started to contend with having
to modify the least-worst option to better suit my needs.


With the last two branches of this blog I've made, I've tried instructions from [Emma The Eng][0]
and [JekyllHub][1] for creating tags that go to posts. The former was helpful just for a beginners' perspective
on how to organize in Jekyll on your own, but the latter features a more robust implementation with al
the bells and whistles you wanted, and perhaps didn't realize were available.

The more robust implementation wouldn't be possible without [jekyll-archives][2], which does a good job
with collecting the names of tags, categories, and even months and years, and publishing 
specific pages where you can view every post that qualifies within one of those.

For now, I'm using a hybrid of the recommendations, which can be tested out below

- [The original which shipped with bear-blog](/tagged/general/)
- [Jekyll-Archives based](/tag/general/)

As you can see, there are still issues with the hybrid method. It doesn't properly reformat the text it quotes,
so if you forget to add a subtitle or description, it could create a mess instead.

[0]: https://emmatheeng.github.io/projects/blog_setup/blog-tags.html
[1]: https://jekyllhub.com/tutorial/2026/02/25/jekyll-tag-category-pages/
[2]: https://github.com/jekyll/jekyll-archives
