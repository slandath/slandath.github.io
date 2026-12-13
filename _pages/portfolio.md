---
title: "Portfolio"
layout: splash
permalink: /
header:
  overlay_color: "#000"
  overlay_filter: "0.5"
  overlay_image: /assets/images/vaporwave-city.jpg
  image_description: "Vaporwave cityscape"
---

{% for app in site.data.apps %}

### [{{app.name}}]({{app.url}})

{{app.description}}

{% endfor %}

## Open Source

Projects marked with the `portfolio` topic on GitHub appear here automatically.

{% assign showcase = site.github.public_repositories | where_exp: "repo", "repo.topics contains 'portfolio'" | where_exp: "repo", "repo.fork != true" | where_exp: "repo", "repo.archived != true" | where_exp: "repo", "repo.name != 'slandath.github.io'" | sort: "pushed_at" | reverse %}
{% for repo in showcase %}

### [{{ repo.name }}]({{ repo.html_url }})

{{ repo.description | default: "No description yet." }}
{% if repo.language %}*Built with {{ repo.language }}.*{% endif %}

{% endfor %}
