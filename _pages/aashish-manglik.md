---
title: Aashish Manglik
permalink: /team/aashish-manglik/
layout: single
---

{% assign person = site.data.authors["manglik-aashish"] %}

<style>
.team-shell { background:#eef6f8; border:1px solid #d7edf0; border-radius:20px; color:#123047; font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,Arial,sans-serif; font-size:.84em; padding:1.5em; }
.team-shell a { color:#007a87; overflow-wrap:anywhere; }
.pi-profile { align-items:start; display:grid; gap:1.6em; grid-template-columns:minmax(220px,360px) 1fr; }
.pi-profile img { aspect-ratio:1/1; border-radius:18px; box-shadow:0 12px 30px rgba(18,48,71,.16); object-fit:cover; object-position:center top; width:100%; }
.pi-profile h2 { color:#123047; font-family:Georgia,"Times New Roman",serif; font-size:1.7em; line-height:1.15; margin:0 0 .3em; }
.pi-role { color:#007a87; font-weight:700; line-height:1.45; }
.pi-bio { line-height:1.6; text-align:justify; }
.pi-links { line-height:1.7; }
@media (max-width:700px) { .pi-profile { grid-template-columns:1fr; } .pi-profile img { max-width:360px; } }
</style>

<div class="team-shell">
<div class="pi-profile">
<img src="{{ person.avatar }}" alt="Photograph of {{ person.name }}">
<div>
<h2>{% include member-name.html person=person %}</h2>
<p class="pi-role">{{ person.bio }}</p>
<p class="pi-links">Email: <a href="mailto:{{ person.email }}">{{ person.email }}</a></p>
<div class="pi-bio">{{ person.fullbio | markdownify }}</div>
<p><a href="/team/lab-members/">Meet the rest of the team →</a></p>
</div>
</div>
</div>
