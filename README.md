# jekyllBear template

A minimal blog site you can use with GitHub Pages to launch your own [bearblog](https://bearblog.dev/)-like blog, without worrying about code and configuration.

I've tried to make this as straightforward as possible, for people who have minimal (or no) experience with Jekyll, Ruby, web hosting, or even GitHub. Sorry because it will likely still be very confusing!

## Testing locally

You don't need to load this on your computer to make changes - GitHub now supports native editing! - 
but if you do, try the following commands:

```sh
bundle install
jekyll serve
```

## Setting this up with GitHub pages

If you choose to use this repository on your own, you'll have to do
a few things to get this to work for you.

1. Obviously: Clone this repository to `you/you.github.io`.   
    Replace `you` with your github username!
2. In your repository, click the Gear next to the About link.  
    Make sure "Use your GitHub Pages website" is selected.
3. Set GitHub Actions to publish the Jekyll site.
    1. Click **"Settings"** at the top bar of the repository.
    2. Click the **"Pages"** section at the left.
    3. You should create a "jekyll.yml" page here.  
        (I haven't seen it recently, so YMMV.)
    4. If changes to your main branch don't automatically build,  
        try updating `runs-on` to `ubuntu-22.04`.

## Configuration to change

### _config.yml

You cannot remove this file, or remove any sections from it, 
without breaking the overall functionality of the blog.
If you don't recognize a feature, it's probably best to leave
it alone.

* Title: What your blog calls itself
* Description: Probably one line
* url: Make sure to set the *full* URL here! Otherwise some links may not work
* links: If you want to modify the top bar, this is where to do it!
* special_links: "links for more focus"

### blog.md; index.md

1. Make sure these two files stick around. You don't need to change them, but you sure can.
2. If you want to move the list of blog posts to index.md, specify the following layout:
    ```yaml
    layout: blog
    ```

### Authors

If you feel like it, you can use the `_authors` folder to create a specific
author profile for multiple blog posts. This is 100% optional, of course,
and if you don't use it, you'll never have to worry about managing it.

Use one of the example files to create an author, and make sure the link works.

### Tags

Thanks to the `jekyll-archives` extension, tags automatically get their
own page. Unlike the theme this was based on, you don't have to create 
a specific page *for* those tags.