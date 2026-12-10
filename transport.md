---
title: S-Bahn and U-Bahn transport
permalink: /transport/
---
# S-Bahn and U-Bahn transport

The city, venue, and starting point are not known yet, so no route guidance is listed. Add verified routes to `_data/routes.yml` before publishing directions.

{% if site.data.routes and site.data.routes.size > 0 %}{% for route in site.data.routes %}<article class="info-card"><h2>{{ route.from }} to {{ route.to }}</h2>{% if route.line %}<p><strong>Line:</strong> {{ route.line }}</p>{% endif %}{% if route.details %}<p>{{ route.details }}</p>{% endif %}</article>{% endfor %}{% else %}<p class="notice">Public transport routes are pending verification.</p>{% endif %}
