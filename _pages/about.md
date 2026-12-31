---
layout: single
classes: wide
header:
  overlay_image: /assets/images/Edinburgh-First-Old-College-Quad.jpg
  overlay_filter: "0.5"
permalink: /
description: "Nickil Maveli - PhD student in NLP at the University of Edinburgh. Research on benchmarking and evaluation of LLMs for code understanding and generation."
excerpt: "Welcome to my personal website!"
title: "Nickil Maveli"
author_profile: true
show_tweet: false
---
# About Me

<div class="notice--warning">
  <i class="fas fa-search"></i> <strong>I am on the job market</strong> for research scientist and postdoctoral positions from summer 2027 onwards. Feel free to reach out!
</div>

Hi! I am Nickil Maveli, a final-year PhD student at the [Institute for Language, Cognition and Computation](http://web.inf.ed.ac.uk/ilcc/) (ILCC), [University of Edinburgh](https://www.ed.ac.uk/), funded by the UKRI CDT in Natural Language Processing Scholarship. I am grateful to be supervised by Prof. [Shay Cohen](http://homepages.inf.ed.ac.uk/scohen/) and Prof. [Antonio Vergari](http://nolovedeeplearning.com/), and I am a member of the [Cohort](https://bollin.inf.ed.ac.uk/) and [APRIL](https://april-tools.github.io/) research labs.

*Most benchmarks tell us what LLMs can generate. I want to know what they comprehend. Code, with its precise semantics and executable ground truth, is the ideal lens for that question.*

My research focuses on **LLMs for Code**, specifically on how well large language models understand code at a semantic level, beyond surface-level generation. I build benchmarks and evaluation frameworks that probe deeper code comprehension: reasoning about functional equivalence, understanding execution via invertibility, and distinguishing genuine algorithmic synthesis from memorized retrieval. I am also interested in low-resource code translation and how program structure can guide learning.

Previously, I interned at [Huawei Edinburgh Research Center](https://www.huawei.com/uk/) (2024). Before my PhD, I worked at [Cookpad](https://cookpad.com/uk) on NLP for recipe understanding and at [Niki](https://en.wikipedia.org/wiki/Niki.ai) on conversational AI. In 2021, I participated in [Google Summer of Code](https://summerofcode.withgoogle.com/) with [Red Hen Lab](https://www.redhenlab.org/) and [FrameNet Brazil](https://www2.ufjf.br/framenetbr-en/). I am also a [Kaggle Competitions Expert](http://kaggle.com/nickil21), having placed in the top 2% across multiple international ML challenges.


# News
<table>
{% for article in site.data.news limit:7 %}
<tr>
{% include recent-news.html %}
</tr>
{% endfor %}
</table>

<div class="center fade-in">
<a href="/news" class="btn btn--info">See more <i class="fas fa-external-link-alt"></i></a>
</div>
