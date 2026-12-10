---
title: Itinerary
permalink: /itinerary/
---
# Itinerary

The programme has not yet been provided. Confirmed sessions will appear here.

{% if site.data.schedule and site.data.schedule.size > 0 %}
{% for item in site.data.schedule %}
<article class="schedule-item"><div class="schedule-time">{{ item.date }} · {{ item.start }}–{{ item.end }}</div><div><strong>{{ item.title }}</strong>{% if item.location %}<br>{{ item.location }}{% endif %}</div></article>
{% endfor %}
{% else %}<p class="notice">Schedule details are pending confirmation.</p>{% endif %}
