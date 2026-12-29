<details class="collapsible-section">
<summary id="domestic-presentations" class="publications-heading">Domestic Conference Presentations</summary>

<div class="publications domestic-presentations">
<ol class="bibliography">
{% for item in site.data.domestic_presentations.main %}
<li>
  <div class="pub-row">
    <div class="col-sm-12">
      <div class="title">{{ item.title }}</div>
      <div class="author">{% for author in item.authors %}{% if author == "柴田圭悟" %}<strong>{{ author }}</strong>{% else %}{{ author }}{% endif %}{% unless forloop.last %}、{% endunless %}{% endfor %}</div>
      <div class="periodical"><em>{{ item.venue }}{% if item.location %}、{{ item.location }}{% endif %}、{{ item.year }}年{% if item.month %}{{ item.month }}月{% endif %}</em></div>
      {% if item.award %}<div class="links"><strong><i class="notes">{{ item.award }}</i></strong></div>{% endif %}
    </div>
  </div>
</li>
{% endfor %}
</ol>
</div>
</details>
