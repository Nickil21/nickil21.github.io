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

<div class="notice--info">
  <i class="fas fa-search"></i> <strong>I am on the job market</strong> for research scientist and postdoctoral positions. Feel free to reach out!
</div>

Hi! I am Nickil Maveli, a final-year PhD student at the [Institute for Language, Cognition and Computation](http://web.inf.ed.ac.uk/ilcc/) (ILCC), [University of Edinburgh](https://www.ed.ac.uk/), funded by the UKRI CDT in Natural Language Processing Scholarship. I am grateful to be supervised by Prof. [Shay Cohen](http://homepages.inf.ed.ac.uk/scohen/) and Prof. [Antonio Vergari](http://nolovedeeplearning.com/), and I am a member of the [Cohort](https://bollin.inf.ed.ac.uk/) and [APRIL](https://april-tools.github.io/) research labs.

My research focuses on **LLMs for Code** — specifically, how well large language models understand code at a semantic level, beyond surface-level generation. I build benchmarks and evaluation frameworks that probe deeper code comprehension: reasoning about functional equivalence, understanding execution via invertibility, and distinguishing genuine algorithmic synthesis from memorized retrieval. I am also interested in low-resource code translation and how program structure can guide learning.

<p>
  <span class="research-tag"><i class="fas fa-code"></i> LLMs for Code</span>
  <span class="research-tag"><i class="fas fa-flask"></i> Benchmarking &amp; Evaluation</span>
  <span class="research-tag"><i class="fas fa-equals"></i> Code Semantics</span>
  <span class="research-tag"><i class="fas fa-brain"></i> Program Synthesis</span>
  <span class="research-tag"><i class="fas fa-language"></i> Code Translation</span>
</p>

<ul class="bio-list">
  <li><i class="fas fa-fw fa-building"></i> Research Intern, <a href="https://www.huawei.com/uk/">Huawei Edinburgh Research Center</a> (2024)</li>
  <li><i class="fas fa-fw fa-briefcase"></i> NLP Engineer, <a href="https://cookpad.com/uk">Cookpad</a> &amp; <a href="https://en.wikipedia.org/wiki/Niki.ai">Niki.ai</a></li>
  <li><i class="fab fa-fw fa-google"></i> <a href="https://summerofcode.withgoogle.com/">Google Summer of Code</a> 2021 — <a href="https://www.redhenlab.org/">Red Hen Lab</a> &amp; <a href="https://www2.ufjf.br/framenetbr-en/">FrameNet Brazil</a></li>
  <li><i class="fab fa-fw fa-kaggle"></i> <a href="http://kaggle.com/nickil21">Kaggle Competitions Expert</a> — top 2% across multiple international ML challenges</li>
</ul>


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
