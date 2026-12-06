---
layout: page
permalink: /thesis-tunes/
title: thesis tunes
description: The songs quoted in my PhD thesis, in the order they appear.
nav: true
nav_order: 9
---

<ol class="tracklist">
  {% for track in site.data.thesis_tunes %}
    <li>
      <a
        class="track no-rule"
        href="https://www.youtube.com/watch?v={{ track.youtube }}"
        target="_blank"
        rel="noopener noreferrer"
        aria-label="{{ track.title }} by {{ track.artist }}, on YouTube"
      >
        <span class="track-no">{{ forloop.index | prepend: '0' | slice: -2, 2 }}</span>
        <span class="track-title">{{ track.title }}</span>
        <span class="track-artist">{{ track.artist }}</span>
        <span class="track-meta">{{ track.album }} · {{ track.year }}</span>
        <span class="track-play" aria-hidden="true"><i class="fa-brands fa-youtube"></i></span>
      </a>
    </li>
  {% endfor %}
</ol>
