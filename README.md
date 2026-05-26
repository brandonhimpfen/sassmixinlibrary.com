# Sass Mixin Library Jekyll Site

This is the Jekyll version of the Sass Mixin Library website. The original design and layout have been preserved, with a blog added through Jekyll posts, layouts, and includes.

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`.

## Blog posts

Add new posts in `_posts` using the filename format:

```text
YYYY-MM-DD-post-title.md
```

Each post should include front matter:

```yaml
---
layout: post
title: Post Title
description: Short summary of the post.
---
```
