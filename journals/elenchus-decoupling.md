---
layout: post
title: "Elenchus: helping decouple the helper"
author: Asif Sayyed
date: 2026-11-28
excerpt: This journal all the decisions I made and why I made them while developing towards updating / refactoring the Elenchus project
tags:
  - project
---
<style>
.post-header h1 {
    font-size: 35px;
}
.post pre,
.post code {
    background-color: #EEEEFF;
    font-size: 13px; /* make code smaller for this post... */
}
</style>

## What is Elenchus

Shameless self-plug to my own journal, read [Elenchus: making of the socratic debate helper](https://asifdotexe.github.io/journals/fallacy-classifier/) to get an understanding of what is Elenchus and do I have such a weird name {% sidenote "weird-name" %} Quiet a few people had a hard time [pronouncing](https://www.youtube.com/watch?v=x8zzB-bgU6I) it but I absoluetely love the name {% endsidenote %} for my own project.

## What is the following note about?

Ideally I would want to keep elenchus as modular as possible as technology can keep growing and the decision in terms of what is the best way to go about will depend on the tools available, so ideally I would want to keep it in a plug and play manner.

![Coupling diagram](../assets/notes_assets/elenchus-decoupling/elenchus-modularity.drawio.png)

{% sidenote "mvp" %} MVP = Minimum viable product, borrowed from agile methodology {% endsidenote %}

Relevant links:
- Elenchus GitHub repository: [https://github.com/Asifdotexe/elenchus](https://github.com/Asifdotexe/elenchus)
- Elenchus releases: [https://github.com/Asifdotexe/Elenchus/releases](https://github.com/Asifdotexe/Elenchus/releases)
- Elenchus issues: [https://github.com/Asifdotexe/Elenchus/issues](https://github.com/Asifdotexe/Elenchus/issues)
- Elenchus website: [https://asifdotexe.github.io/Elenchus/](https://asifdotexe.github.io/Elenchus/)
- Elenchus documentation: [https://asifdotexe.github.io/Elenchus/docs](https://asifdotexe.github.io/Elenchus/docs)
