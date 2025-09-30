---
layout: page
title: "Shop"
permalink: /shop/
---

# Our Products (Preview)

> We’re getting our catalog ready. Items appear below only when we’ve added their image files in **/assets/img/products/**.

<div class="grid">
{% for n in (1..10) %}
  {% assign img_path = "/assets/img/products/product" | append: n | append: ".png" %}
  {% assign img_file = site.static_files | where: "path", img_path | first %}
  {% if img_file %}
    {% include product-card.html
      product_number=n
      img_path=img_path
      title="Product " | append: n %}
  {% endif %}
{% endfor %}
</div>
