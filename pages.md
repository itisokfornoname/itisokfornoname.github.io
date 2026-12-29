---
title: All Pages
---

<style>
  header, .page-header, .markdown-body > h1:first-child, .markdown-body > h2:nth-child(2), .markdown-body > p:nth-child(3) {
    display: none !important;
  }
  html, body {
    background-color: #000000 !important;
    color: #ffffff !important;
    margin: 0 !important;
    padding: 0 !important;
    min-height: 100vh !important;
    width: 100% !important;
  }
  .markdown-body {
    background-color: #000000 !important;
    color: #ffffff !important;
    max-width: 900px !important;
    margin: 0 auto !important;
    padding: 32px 20px !important;
    min-height: 100vh !important;
    box-sizing: border-box !important;
  }
  a { color: #58a6ff !important; }
  h1, h2 { border-bottom-color: #333333 !important; }
</style>

[Home](/) | [About](/about.html) | [Projects](/projects.html) | [Pages](/pages.html)

# All Pages
Here is a list of every page on this site:

<ul>
{% for p in site.pages %}
  {% if p.url contains '.html' or p.url == '/' %}
    {% unless p.name == 'pages.md' or p.name == '404.html' %}
      <li><a href="{{ p.url | relative_url }}">{{ p.title | default: p.name | remove: '.md' | remove: '.html' }}</a></li>
    {% endunless %}
  {% endif %}
{% endfor %}
</ul>
