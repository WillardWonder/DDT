---
layout: page
title: "Find Us Online"
permalink: /social/
---

## Follow Daddy Daughter Trapping Supplies

<ul>
{% for s in site.data.social %}
  <li><a href="{{ s.url }}" rel="me noopener" target="_blank">{{ s.name }}</a></li>
{% endfor %}
</ul>
