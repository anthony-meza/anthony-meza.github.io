---
layout: page
title: link # tab label in the navbar
permalink: /link/ # this page's own address; must be unique if you copy this file
nav: false # set to true to show this as a navbar tab
nav_order: 9 # tab position (lower = further left)
# Where the tab sends visitors: a file/page on this site (e.g. /assets/pdf/my_cv.pdf) or a full https:// URL.
# TODO: replace the dummy target.
target: /assets/pdf/example_pdf.pdf
---

{% comment %}
Sends visitors straight to `target` (set above). The theme's own `redirect:` setting waits 3 seconds, so this page
uses `target:` instead. Full URLs are used as-is; site paths get the site's base URL added. The link is a fallback
in case the redirect is blocked.
{% endcomment %}

{% if page.target contains '://' %}
{% assign destination = page.target %}
{% else %}
{% assign destination = page.target | relative_url %}
{% endif %}

<script>
  window.location.replace("{{ destination }}");
</script>

<noscript><meta http-equiv="refresh" content="0; url={{ destination }}"></noscript>

Redirecting to <a href="{{ destination }}">{{ destination }}</a>…
