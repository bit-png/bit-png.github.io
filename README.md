# jekyllBear template

A minimal blog site you can use with GitHub Pages to launch your own [bearblog](https://bearblog.dev/)-like
blog, without worrying about code and configuration.

## Testing locally

You don't need to load this on your computer to make changes - GitHub now supports native editing! - 
but if you do, try the following commands:

```sh
bundle install
jekyll serve
```

## Configuration to change

### _config.yml

* Title: What your blog calls itself
* Description: Probably one line


### blog.md; index.md

If you want to move the list of blog posts to index.md, specify the following layout:

```
layout: blog
```
