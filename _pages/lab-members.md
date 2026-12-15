---
title: Lab Members
permalink: /team/lab-members/
layout: single
---

<style>
body { overflow-x: clip; }
.members-shell {
  background: #ffffff;
  color: #052049;
  border: none;
  border-radius: 20px;
  padding: 1.5em;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
  font-size: 0.84em;
}
.team-intro { font-size: 1.02em; line-height: 1.55; margin: 0 0 1.2em; }
.members-group-title {
  color: #052049;
  font-family: Helvetica, Arial, sans-serif;
  font-size: 1.45em;
  line-height: 1.2;
  margin: 1.2em 0 0.7em;
  padding-bottom: 0.35em;
  border-bottom: 1px solid #d9e2ef;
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
  display: flex;
  flex-direction: column;
  position: relative;
  background: #ffffff;
  border: 1px solid #d9e2ef;
  border-radius: 18px;
  overflow: hidden;
  box-shadow: 0 10px 25px rgba(5, 32, 73, 0.10);
  outline: none;
}
.member-card:focus-visible {
  box-shadow: 0 0 0 3px #ffffff, 0 0 0 6px #c9a227;
}
.member-card img {
  display: block;
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: cover;
  object-position: center top;
  border-radius: 18px 18px 0 0;
  background: linear-gradient(135deg, #052049, #c9a227);
}
.member-card-body { display: flex; flex-direction: column; min-height: 12.5em; padding: 1.1em 1.2em 1.25em; }
.member-card h2 {
  color: #052049;
  font-family: Helvetica, Arial, sans-serif;
  font-size: 1.10em;
  line-height: 1.2;
  margin: 0 0 0.35em;
}
.member-card h2 a { color: #052049; text-decoration: none; }
.member-card h2 a:hover { color: #18427a; text-decoration: underline; }
.member-role {
  font-family: Helvetica, Arial, sans-serif;
  color: #8a6d14;
  font-weight: 700;
  margin: 0 0 0.45em;
}
.member-role p { margin: 0; }
.member-links {
  font-size: 0.88em;
  margin: 0 0 0.8em;
  overflow-wrap: anywhere;
}
.member-links a { color: #18427a; }
.member-bio {
  font-family: Verdana, Geneva, sans-serif;
  font-size: 0.94em;
  line-height: 1.5;
  text-align: justify;
  overflow-wrap: break-word;
}
.member-bio p { margin-top: 0; }
.member-bio a { color: #18427a; overflow-wrap: anywhere; }
.member-details { display: none; margin-top: 0.85em; padding-top: 0.85em; border-top: 1px solid #d9e2ef; }
.member-card.open .member-details { display: block; }
.member-toggle {
  align-self: flex-start;
  display: inline-block;
  margin-top: auto;
  padding: 0.38em 0.75em;
  border: 1px solid #c9a227;
  border-radius: 999px;
  background: #ffffff;
  color: #052049;
  font: inherit;
  font-size: 0.88em;
  font-weight: 700;
  cursor: pointer;
}
.member-toggle:hover { background: #f4f6fa; }
.member-toggle:focus-visible { outline: 3px solid rgba(201, 162, 39, 0.40); outline-offset: 2px; }
.former-member {
  background: rgba(255, 255, 255, 0.72);
  border: 1px solid #d9e2ef;
  border-radius: 14px;
  padding: 0.9em 1.1em;
  margin: 0 0 0.8em;
}
.former-member h3 {
  color: #052049;
  font-family: Georgia, "Times New Roman", serif;
  margin: 0 0 0.3em;
}
.former-member p { margin: 0; }
.members-shell a { color: #18427a; }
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
{% assign groups = "Graduate students,Postdocs,Staff" | split: "," %}

{% for group in groups %}
{% capture cards %}
{% assign sorted_authors = site.data.authors | sort %}
{% for author in sorted_authors %}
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
<article class="member-card">
{% if member.avatar %}<img src="{{ member.avatar }}" alt="Photograph of {{ member.name }}">{% endif %}
<div class="member-card-body">
<h2>{% include member-name.html person=member %}</h2>
{% if member.bio %}<div class="member-role">{{ member.bio | markdownify }}</div>{% endif %}
<button class="member-toggle" type="button" aria-expanded="false">Read bio</button>
<div class="member-details">
{% if links != "" %}<p class="member-links">{{ links }}</p>{% endif %}
{% if member.fullbio %}<div class="member-bio">{{ member.fullbio | markdownify }}</div>{% endif %}
{% if links == "" and member.fullbio == blank %}<div class="member-bio"><p>Bio coming soon.</p></div>{% endif %}
</div>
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
document.querySelectorAll(".member-toggle").forEach(function (button) {
  button.addEventListener("click", function () {
    var card = button.closest(".member-card");
    var open = card.classList.toggle("open");
    button.setAttribute("aria-expanded", open ? "true" : "false");
    button.textContent = open ? "Close bio" : "Read bio";
  });
});
</script>
