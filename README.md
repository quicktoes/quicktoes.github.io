# Quicktoes

**Some things to bear in mind:** 

1. This is a website to post ideas and thoughts.
2. Below are some ways written to add blogs in jekyll.


A ready-to-deploy Jekyll blog using the Minima theme.

## Add a blog post

Create a Markdown file inside `_posts/`. The filename must start with the date:

`_posts/YYYY-MM-DD-your-article-title.md`

Copy the contents of `POST_TEMPLATE.md` into the new file, replace the title and date, and write your article in Markdown.

Example:

```markdown
---
layout: post
title: "My article"
date: 2026-12-10
categories: [general]
---

Your article content...
```

You can use any categories you want, or leave `categories` empty.

## Add a standalone page

Create a Markdown file anywhere outside folders beginning with `_`, and give it front matter:

```yaml
---
layout: page
title: "Page title"
permalink: /page-url/
---
```

For example, `notes/example.md` with `permalink: /notes/example/` will be available at `/notes/example/`.

## Publish the site

1. Create a GitHub repository named **quicktoes.github.io** under the `quicktoes` account.
2. Upload the contents of this folder to the repository root (not the ZIP file itself).
3. Ensure the default branch is `main`.
4. In GitHub, open **Settings → Pages** and set the build/deployment source to **GitHub Actions**.
5. Push your changes. The included workflow builds and deploys the site automatically.

After that, every push to `main` will trigger a new deployment.

## Important

The `_posts` folder is only for dated blog articles. Other Markdown files are standalone pages and need front matter with a `permalink`.
