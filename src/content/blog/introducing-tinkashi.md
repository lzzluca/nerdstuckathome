---
title: "Introducing Tinkashi: a cosy place to write a novel"
date: 2026-12-25
excerpt: "The writing app I have been building for months has a name, a site and its first testers. A tour of what it is today: the three pillars it stands on, a few features, the site, and how to host it yourself."
tags: ["ai"]
draft: false
---

The writing app I have been writing about here since [A day with Ink](/posts/a-day-with-ink) has a name now: Tinkashi. It opened to its first testers on 24 December, so I would like to spend a few lines on what it is today.

The links first:

- the site: [tinkashi.com](https://tinkashi.com/?ref=blog)
- the app: [app.tinkashi.com](https://app.tinkashi.com/), with a free trial to start, no card and no key
- the code: [github.com/lzzluca/tinkashi](https://github.com/lzzluca/tinkashi)

Explaining how Ink works inside is not the goal of this post (the one linked above covers that part): this is a tour of the app.

Table of contents

1. What it is
2. The three pillars
3. A few more features
4. The site
5. Host it yourself
6. Known issues

## What it is

Tinkashi is for people who know what their story is and get stuck putting it on the page. You plan your novel in it: scenes on a timeline, the plot, the characters, your notes. Ink, the AI that lives in the app, sits in the chat on the right and writes the scenes under your direction.

Ink is also a small white cat with a drop of ink on its forehead (!), and it can keep you company on the chat panel while you write.

![The app: books and their sections on the left, the timeline of scenes in the middle, Ink in the chat on the right](/images/posts/tinkashi-app.webp)

<!-- TODO (Luca): one line on where the name comes from, if you want to tell it. -->

## The three pillars

The app stands on three pillars, and the guide opens with them too.

### 1. A place to write in

The interface is made to bring you into a creative space, so Tinkashi has wallpapers: a room, a harbour and, these days, a Christmas one. Each wallpaper follows the seasons and has its own sounds, which you can turn off. The scenes are drawn in SVG and animated with CSS, with no photo and no video behind them, so the snow can fall without the page getting heavy.

![The Xmas wallpaper, seen whole](/images/posts/tinkashi-preview-xmas.webp)

![The Room wallpaper in autumn, seen whole](/images/posts/tinkashi-preview-room-autumn.webp)

I spent more time on this pillar than I expected, and I'm not a designer, so you can like the result or not. Anyway, I believe it matters: a novel takes months, and I would rather spend them in a place I like.

<!-- TODO (Luca): the paragraph above is my guess at how you feel about it. Rewrite or cut. -->

### 2. Ink at every step

There is no fixed order. You can start from the plot and ask Ink to break it into its main scenes, or start from the scenes you already see and ask what is missing between two of them. A scene that holds several moments can be split, and when a scene is small enough, Ink writes its prose.

The rule from the first day is still there: Ink writes nothing into the book on its own. What it makes arrives in the timeline as a proposal with a dashed border, and you accept it or discard it.

![Scenes Ink proposed, with a dashed border, below the scenes already in the book](/images/posts/tinkashi-timeline.webp)

Ink also reviews, one thing at a time: "Is there a hole in the story?" checks cause and effect, "Where does it drag?" checks the pace.

### 3. Your book in order

While you talk with Ink you settle things, and Ink knows where each of them belongs: a rule for the whole book goes in the book's instructions, a fact about a character on that character's card, an idea for later in a note.

Little example: you say "from now on, Marta never swears" in the middle of a chat about scene 12. Ink adds a line to Marta's card, and next week, when it writes scene 30, the line is there. Each line it saves shows in the chat, and you can delete it like any other text.

That means: you don't have to stop the conversation and file things yourself.

## A few more features

- Import a folder of files you already wrote: they become scenes.
- Export the book as a Word document or as markdown, divided by chapters, or as a zip you can import again.
- A story structure, if you want one: three acts, the hero's journey or Save the Cat. With none chosen, nothing is missing.
- Your own model. After the trial, Ink runs on your key from Anthropic, OpenAI, Google, Mistral or DeepSeek, and under each reply a small line shows the tokens it used.
- Your instructions, in your own words, for one book or for all of them. A popular one: make the prose sound less like an AI.

## The site

[tinkashi.com](https://tinkashi.com/?ref=blog) has a short trailer on the home page, a [guide](https://tinkashi.com/guide/?ref=blog) that opens with a demo of under three minutes, a blog for what changes, and the privacy notice and terms.

The site and the app have no tracking and no ads. To know whether anybody visits I read the server's own logs, which is less comfortable than a dashboard (I had to write a small script to make sense of them), but nothing is loaded in your browser for it.

## Host it yourself

The code is public, source available under the Sustainable Use License (the one n8n uses). You can run your own Tinkashi with Docker: two files to download, a few secrets to generate, `docker compose up -d`. Your books then never leave your machine. The [self-host guide](https://tinkashi.com/guide/self-host/?ref=blog) has the steps.

On your own instance there is no trial: each account adds its own key.

Under the hood it is React and Vite on the front, Fastify and PostgreSQL behind, and the Vercel AI SDK to talk to the models. I built it with Claude Code as my pair.

## Known issues

- It is an early test version: you will meet bugs.
- It is made for a desktop screen. On a phone you only get a panel telling you so.
- When the trial is used up you need a key of your own, and your provider bills you for it.
- Ink finds words as written, not meanings: "In which scene does the red umbrella appear?" works, a search by idea doesn't yet.

What testers tell me shapes what comes next, so if you try it, tell me what you expected and didn't find: [feedback@tinkashi.com](mailto:feedback@tinkashi.com), or the [discussions on GitHub](https://github.com/lzzluca/tinkashi/discussions).

I hope you like it, and thanks for reading!
