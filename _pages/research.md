---
permalink: /research/
title: "Research"
---

<style>
.research-shell { font-size: 0.84em; }
.research-list { display: grid; gap: 3em; margin-top: 1.4em; }
.research-card {
  display: grid;
  grid-template-columns: minmax(180px, 32%) 1fr;
  gap: 1.6em;
  align-items: center;
}
.research-card:nth-child(even) { grid-template-columns: 1fr minmax(180px, 32%); }
.research-card:nth-child(even) .research-image { order: 2; }
.research-card:nth-child(even) .research-text { order: 1; }
.research-image { text-align: center; }
.research-image img {
  max-width: 100%;
  max-height: 13em;
  object-fit: contain;
}
.research-text h2 {
  color: #052049;
  margin-top: 0;
  padding-bottom: 0.35em;
  border-bottom: 2px solid #c9a227;
}
.research-body { text-align: justify; }
.research-body p:last-child { margin-bottom: 0; }
@media (max-width: 700px) {
  .research-card,
  .research-card:nth-child(even) { grid-template-columns: 1fr; }
  .research-card:nth-child(even) .research-image { order: 1; }
  .research-card:nth-child(even) .research-text { order: 2; }
  .research-image img { max-height: 10em; }
}
</style>

<div class="research-shell">
  <div class="research-list">
  {% assign interests = site.research | sort: "index" %}
  {% for interest in interests %}
    <section class="research-card">
      <div class="research-image">
        <img src="{{ interest.image }}" alt="{{ interest.image_alt }}">
      </div>
      <div class="research-text">
        <h2>{{ interest.name }}</h2>
        <div class="research-body">
          {{ interest.content }}
        </div>
      </div>
    </section>
  {% endfor %}
  </div>
</div>
