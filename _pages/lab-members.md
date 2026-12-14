---
title: Lab Members
permalink: /team/lab-members/
layout: single
---

<style>
body { overflow-x: clip; }
.members-shell {
  background: #eef6f8;
  color: #123047;
  border: 1px solid #d7edf0;
  border-radius: 20px;
  padding: 1.5em;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
  font-size: 0.84em;
}
.team-intro { font-size: 1.02em; line-height: 1.55; margin: 0 0 1.2em; }
.members-group-title {
  color: #123047;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 1.45em;
  line-height: 1.2;
  margin: 1.2em 0 0.7em;
  padding-bottom: 0.35em;
  border-bottom: 3px solid #0097a7;
}
.members-group-title:first-child { margin-top: 0; }
.member-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 1.25em;
  align-items: start;
}
.member-grid--single { max-width: 460px; }
.member-card {
  position: relative;
  background: #ffffff;
  border: 1px solid #d7edf0;
  border-radius: 18px;
  overflow: visible;
  box-shadow: 0 10px 25px rgba(18, 48, 71, 0.10);
  outline: none;
}
.member-card:focus-visible {
  box-shadow: 0 0 0 3px #ffffff, 0 0 0 6px #0097a7;
}
.member-card img {
  display: block;
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  object-position: center top;
  border-radius: 18px 18px 0 0;
  background: linear-gradient(135deg, #123047, #0097a7);
}
.member-card-body { padding: 1.1em 1.2em 1.25em; }
.member-card h2 {
  color: #123047;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 1.28em;
  line-height: 1.2;
  margin: 0 0 0.35em;
}
.member-card h2 a { color: #123047; text-decoration: none; }
.member-card h2 a:hover { color: #007a87; text-decoration: underline; }
.member-role {
  color: #007a87;
  font-weight: 700;
  margin: 0 0 0.45em;
}
.member-role p { margin: 0; }
.member-links {
  font-size: 0.88em;
  margin: 0 0 0.8em;
  overflow-wrap: anywhere;
}
.member-links a { color: #007a87; }
.member-bio {
  font-size: 0.94em;
  line-height: 1.5;
  text-align: justify;
  overflow-wrap: break-word;
}
.member-bio p { margin-top: 0; }
.member-bio a { color: #007a87; overflow-wrap: anywhere; }
.member-overlay {
  position: absolute;
  top: 0;
  left: calc(100% + 14px);
  z-index: 20;
  width: min(340px, 82vw);
  max-height: min(640px, 82vh);
  overflow-y: auto;
  padding: 1.15em;
  color: #ffffff;
  background: rgba(10, 42, 61, 0.97);
  border: 1px solid rgba(125, 211, 216, 0.45);
  border-radius: 16px;
  box-shadow: 0 18px 40px rgba(18, 48, 71, 0.28);
  opacity: 0;
  visibility: hidden;
  transform: translateX(-8px);
  transition: opacity 180ms ease, transform 180ms ease, visibility 180ms ease;
}
.member-overlay::before {
  content: "";
  position: absolute;
  top: 0;
  left: -14px;
  width: 14px;
  height: 100%;
}
.member-grid > .member-card:nth-child(even) .member-overlay {
  left: auto;
  right: calc(100% + 14px);
  transform: translateX(8px);
}
.member-grid > .member-card:nth-child(even) .member-overlay::before {
  left: auto;
  right: -14px;
}
.member-grid > .member-card.overlay-left .member-overlay {
  left: auto;
  right: calc(100% + 14px);
  transform: translateX(8px);
}
.member-grid > .member-card.overlay-left .member-overlay::before {
  left: auto;
  right: -14px;
}
.member-grid > .member-card.overlay-right .member-overlay {
  left: calc(100% + 14px);
  right: auto;
  transform: translateX(-8px);
}
.member-grid > .member-card.overlay-right .member-overlay::before {
  left: -14px;
  right: auto;
}
.member-grid > .member-card.overlay-left:hover .member-overlay,
.member-grid > .member-card.overlay-left:focus-within .member-overlay,
.member-grid > .member-card.overlay-right:hover .member-overlay,
.member-grid > .member-card.overlay-right:focus-within .member-overlay {
  transform: translateX(0);
}
.member-card:hover,
.member-card:focus-within { z-index: 30; }
.member-overlay h3 {
  color: #ffffff;
  font-family: Georgia, "Times New Roman", serif;
  font-size: 1.25em;
  line-height: 1.2;
  margin: 0 0 0.3em;
}
.member-overlay .member-role { color: #7dd3d8; }
.member-overlay .member-links a,
.member-overlay .member-bio a { color: #7dd3d8; }
@media (hover: hover) and (min-width: 901px) {
  .member-card:hover .member-overlay,
  .member-card:focus-within .member-overlay {
    opacity: 1;
    visibility: visible;
    transform: translateX(0);
  }
}
@media (max-width: 900px) {
  .member-overlay {
    position: static;
    width: auto;
    max-height: none;
    border-radius: 0 0 18px 18px;
    box-shadow: none;
    display: none;
    opacity: 1;
    visibility: visible;
    transform: none;
  }
  .member-overlay::before { display: none; }
  .member-card:hover .member-overlay,
  .member-card:focus-within .member-overlay { display: block; }
}
.former-member {
  background: rgba(255, 255, 255, 0.72);
  border: 1px solid #d7edf0;
  border-radius: 14px;
  padding: 0.9em 1.1em;
  margin: 0 0 0.8em;
}
.former-member h3 {
  color: #123047;
  font-family: Georgia, "Times New Roman", serif;
  margin: 0 0 0.3em;
}
.former-member p { margin: 0; }
.members-shell a { color: #007a87; }
@media (max-width: 600px) {
  .members-shell { padding: 1em; border-radius: 14px; }
  .member-grid { grid-template-columns: 1fr; }
}
</style>

<div class="members-shell">

{% comment %}
  Current members are grouped by their "bio" field in _data/authors.yml:
  it mentions a professor, a postdoc, or a graduate student; anyone else is Staff.
{% endcomment %}
{% assign groups = "Postdocs,Graduate students,Staff" | split: "," %}

{% for group in groups %}
{% capture cards %}
{% for author in site.data.authors %}
{% assign member = author[1] %}
{% if member.member %}
{% if member.current %}

{% assign role = member.bio | downcase %}
{% assign member_group = "Staff" %}
{% if role contains "professor" %}
{% assign member_group = "PI" %}
{% elsif role contains "postdoc" %}
{% assign member_group = "Postdocs" %}
{% elsif role contains "graduate" %}
{% unless role contains "undergraduate" %}
{% assign member_group = "Graduate students" %}
{% endunless %}
{% endif %}

{% if member_group == group %}
{% capture links %}
{%- if member.email %} · Email: <a href="mailto:{{ member.email }}">{{ member.email }}</a>{% endif -%}
{%- if member.website %} · <a href="{{ member.website }}">Personal website</a>{% endif -%}
{% endcapture %}
{% assign links = links | strip | remove_first: "· " %}
<article class="member-card" tabindex="0" aria-label="More about {{ member.name }}">
{% if member.avatar %}<img src="{{ member.avatar }}" alt="Photograph of {{ member.name }}">{% endif %}
<div class="member-card-body">
<h2>{% include member-name.html person=member %}</h2>
{% if member.bio %}<div class="member-role">{{ member.bio | markdownify }}</div>{% endif %}
</div>
<div class="member-overlay">
<h3>{{ member.name }}</h3>
{% if member.bio %}<div class="member-role">{{ member.bio | markdownify }}</div>{% endif %}
{% if links != "" %}<p class="member-links">{{ links }}</p>{% endif %}
{% if member.fullbio %}<div class="member-bio">{{ member.fullbio | markdownify }}</div>{% endif %}
{% if links == "" and member.fullbio == blank %}<div class="member-bio"><p>Bio coming soon.</p></div>{% endif %}
</div>
</article>
{% endif %}

{% endif %}
{% endif %}
{% endfor %}
{% endcapture %}

{% assign cards = cards | strip %}
{% if cards != "" %}
{% case group %}
{% when "Postdocs" %}{% assign group_title = "Postdoctoral Scholars" %}
{% when "Graduate students" %}{% assign group_title = "Graduate Students" %}
{% when "Staff" %}{% assign group_title = "Staff & Specialists" %}
{% else %}{% assign group_title = group %}
{% endcase %}
<h1 class="members-group-title">{{ group_title }}</h1>
<div class="member-grid">
{{ cards }}
</div>
{% endif %}
{% endfor %}

</div>

<script>
(function () {
  var PANEL = 354; /* panel width (340) + gap (14) */
  function place(card) {
    if (window.innerWidth <= 900) return;
    var rect = card.getBoundingClientRect();
    var opensLeft = rect.right + PANEL > window.innerWidth - 8;
    card.classList.toggle("overlay-left", opensLeft);
    card.classList.toggle("overlay-right", !opensLeft);
  }
  document.querySelectorAll(".member-card").forEach(function (card) {
    card.addEventListener("mouseenter", function () { place(card); });
    card.addEventListener("focusin", function () { place(card); });
  });
})();
</script>
