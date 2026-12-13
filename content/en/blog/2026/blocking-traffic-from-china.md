---
title: "Where the Blocking Began"
date: 2026-11-08T21:30:18+08:00
lastmod: 2026-12-13T22:52:02+08:00
tags: ["essay"]
slug: "blocking-traffic-from-china"
translationKey: "blocking-traffic-from-china"
summary: "Why I decided to block all traffic from China to my own content."
showtoc: false
---

> **Update (2026-12-13):** I have since lifted the block. Blanket-blocking my entire domains meant my own GitHub acceleration proxy and LLM relay services could no longer be called from within China, creating unnecessary headaches for myself. Going forward, simply keeping workplace-related information out of my public content is enough.

This past Friday, near the end of the workday, I was working on something for my boss when a call suddenly came in. The caller said he was from my workplace's information center. They had found an organization on GitHub using the workplace's logo and name, and he wanted me to delete it at once.

That organization was one I had created. I kept there the LLM prompts I use day to day, along with some of my vibe-coding projects.

Hearing this left me with mixed feelings. I said I would delete it right away - and I did - but the whole episode still shook me. My workplace now apparently runs an active monitoring system: run a keyword search, pinpoint the individual, and then "carry out the corresponding work."

![A colleague warns that checks have been strict lately, via keyword searches](https://i.see.you/2026/11/08/oF8j/20261108213736126.webp)

Luckily, a colleague I know had been assigned to work at the information center, so the person in charge there could reach me directly. Otherwise, had it been reported to senior management first, then passed down level by level to my department head, who would then have summoned me for a talk, another round of criticism would have been unavoidable.

After this episode, I decided to block domestic traffic altogether. I had considered it before, but could never bring myself to do it. Now I could. Before leaving work that Friday, I had ChatGPT operate my browser and add this blocking rule to every domain I own on Cloudflare. At the same time, I had it set all my GitHub repositories and other content to private.

On a side note, I hadn't updated the blog in September or October because I was simply too busy - this week alone, invigilating exams and attending training back to back has kept me spinning. This blocking serves no other purpose than to keep crawlers from China from causing trouble and to protect my privacy.

In real life, just be a nobody. Don't tell everyone everything. Always keep a low profile; always bide your time. If someone asks which AI you use, just say a domestic one.

![Secretly using overseas models; if anyone asks, say it's a domestic one](https://i.see.you/2026/11/08/Bn0t/20261108214343957.webp)

I'm writing this down to clear my head, so that tomorrow I can keep moving forward.

*This post was polished by Muse Wonder Full 1.0.*
