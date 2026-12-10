---
title: Recommended accommodation
permalink: /accommodation/
---
# Recommended accommodation

No hotels have been verified or recommended yet. The organisers can add confirmed options to `_data/hotels.yml`.

{% if site.data.hotels and site.data.hotels.size > 0 %}
<div class="card-grid">{% for hotel in site.data.hotels %}<article class="info-card"><h2>{{ hotel.name }}</h2>{% if hotel.address %}<p>{{ hotel.address }}</p>{% endif %}{% if hotel.notes %}<p>{{ hotel.notes }}</p>{% endif %}{% if hotel.url %}<p><a href="{{ hotel.url }}">Visit accommodation website</a></p>{% endif %}</article>{% endfor %}</div>
{% else %}<p class="notice">Accommodation recommendations are pending verification.</p>{% endif %}
