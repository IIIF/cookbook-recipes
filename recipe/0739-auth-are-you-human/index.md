---
title: IIIF Auth 2.0 Filtering Out Automated Requests
id: 739
layout: recipe
tags: [presentation]
summary: "People should be able to get through but not bots."
v4-viewers:  
topic: 
 - basic
 - auth
top_tabs:
  - label: Version 4
    content: "{% capture my_include %}{%- include_relative v4/recipe.md version='4' -%}{% endcapture %}{{ my_include | markdownify }}"
---

{{ theme.block-center-start }}

{% include blocks/tabs.html  tabs=page.top_tabs %}

{{ theme.block-end }}
<script>
  if (!window.location.hash) {
    let el = document.getElementById("version-4-heading");
    el.className += " is-active";
  }  
</script>