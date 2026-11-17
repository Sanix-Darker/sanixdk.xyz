---
name: sanixdk-blog
description: Write, add, deploy or update a blog post on sanixdk.xyz - turn a draft (.md) into a post with its assets and its listing entry, commit it, push it, rebuild the site on the server and check it live. Use when the owner asks for a new blog post, to publish or deploy a post, to fix a published post, or to rebuild sanixdk.xyz.
---

# sanixdk.xyz blog posts

The site is a small C static-site generator (`main.c`, `lib/`) that turns `content/*.md` into `public/`.
Only the Markdown and the assets are versioned; `public/` (except `public/assets/style.css`) is built and ignored.

## Hard rules

- **Commit attribution.** Every commit is authored and committed as `sanix-darker <s4nixd@gmail.com>`. Never add a
  `Co-Authored-By:` trailer for Claude, Codebuff or any tool, and no "Generated with ..." line. Before a push:
  `git log origin/master..master --format='%an <%ae>|%cn <%ce>%n%B' | grep -iE 'claude|anthropic|codebuff'` prints nothing.
- **Commit the post before `make build`.** `make build` writes its HTML templates into every file under `content/`, then
  runs `git restore ./content/`. That only cleans tracked files: an uncommitted post keeps the injected HTML
  (`<!DOCTYPE html>`, giscus, scripts), and an uncommitted change to a tracked file (`metadatas.txt`) is wiped.
- **Writing rules** for posts: `~/github/AGENTS.md`, "sanixdk.xyz Blog And Article Writing" (Simplified Technical English
  where it fits, Zinsser, the forbidden AI-like patterns). Personal, warm posts keep their voice.
- Do not push or deploy when the owner said to wait for their review.

## 1. The post

`content/blogs/<slug>.md`, the slug the title in lowercase words joined by `-`. Same form as
`content/blogs/i-added-a-brain-to-my-fridge-it-backfired-hard-1-3.md`:

```markdown
<img src="https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/<slug>/head.png" />

## THE TITLE IN CAPITALS
`2026-11-17 10:15AM` • 6 min read • **#tag** **#tag**

---

<div id="toc-container"></div>

---

Body. Sections are `###` headings in capitals.

![alt text](https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/<slug>/picture.png)
```

- Read time: words / 230, rounded (`wc -w`).
- Images in Markdown form; HTML only where Markdown cannot (a width: `<img src="..." width="320" />`).
- Video (as in `how-to-make-a-password-generator-using-brainfuck-part-2-3.md`):

  ```html
  <video style="width: 100%;" controls preload="metadata" poster="https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/<slug>/poster.png">
    <source src="https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/<slug>/film.mp4" type="video/mp4">
  </video>
  ```

## 2. Assets

`content/assets/<slug>/`: the head image and every picture of the post. jsDelivr serves files up to 20 MB, so a
video must be smaller:

```sh
ffmpeg -i in.mp4 -vf scale=-2:720 -c:v libx264 -preset slow -crf 28 -maxrate 1100k -bufsize 2200k \
  -c:a aac -b:a 96k -movflags +faststart content/assets/<slug>/film.mp4      # 2 min -> about 6 MB
```

The CDN links only resolve after the push.

## 3. The listing

A new entry at the **top** of `content/metadatas.txt` (newest first), then a blank line:

```text
path: ./content/blogs/<slug>.md
link: /blogs/<slug>
title: THE TITLE IN CAPITALS
image: https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/<slug>/head.png
date: 2026-11-17 10:15AM
tags: #tag #tag
time: 6 min
```

`hidden: true` after `path:` keeps a post out of the list (a draft that is online by its link only).

## 4. Commit, then check the build

```sh
git add content/blogs/<slug>.md content/assets/<slug> content/metadatas.txt
git commit -m "docs(blog): publish <short name> post"          # as sanix-darker, no trailers
make build                                                    # needs gcc; restores content/ after
ls public/blogs/<slug>.html && grep -c "<slug>" public/blogs.html
git status --short                                            # must be clean
```

## 5. Deploy

Production: `178.105.18.9`, Caddy serves `https://sanixdk.xyz` (and `www.`) on `:8443` behind Cloudflare, straight from
`/home/l/sanixdk.xyz/public`, a git checkout owned by user `l`. SSH as `root` with `/home/dk/ACTUALC/ssh/id_kil` loaded in
an agent (passphrase-protected: the owner loads it; never try other keys).

```sh
git push origin master
ssh root@178.105.18.9 'bash -s' <<'EOF'
set -Eeuo pipefail
B=/home/l/sanixdk.xyz-public.bak-$(date +%Y%m%d%H%M%S).tgz
tar -czf $B -C /home/l/sanixdk.xyz public && chown l:l $B
cd /home/l/sanixdk.xyz
runuser -u l -- git pull -q --ff-only origin master
runuser -u l -- make build | tail -1
runuser -u l -- git status -sb | head -3
EOF
```

`make build` empties `public/` for a few seconds while it builds; no Caddy reload is needed. A pull that is not a fast
forward (history rewritten on GitHub) is resolved with the owner, never with a reset on the server on your own.

## 6. Check live

With the user agent `OpenAI File Downloader, XaiImageApiFetch/1.0` (AGENTS.md):

```sh
UA="OpenAI File Downloader, XaiImageApiFetch/1.0"
curl -sS -A "$UA" -o /dev/null -w '%{http_code}\n' https://sanixdk.xyz/blogs/<slug>       # 200
curl -sS -A "$UA" https://sanixdk.xyz/blogs/ | grep -c "<slug>"                          # listed
curl -sS -A "$UA" -o /dev/null -r 0-1023 -w '%{http_code}\n' \
  https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/<slug>/head.png   # 206
```

Roll back a bad build: `tar -xzf /home/l/sanixdk.xyz-public.bak-<time>.tgz -C /home/l/sanixdk.xyz` as root, then
`chown -R l:l /home/l/sanixdk.xyz/public`.
