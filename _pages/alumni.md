---
title: Alumni
permalink: /team/alumni/
layout: single
---

<style>
.team-shell { background:#eef6f8; border:1px solid #d7edf0; border-radius:20px; color:#123047; font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,Arial,sans-serif; font-size:.84em; padding:1.5em; }
.team-shell a { color:#007a87; }
.alumni-intro { line-height:1.55; margin-top:0; }
.alumnus { background:rgba(255,255,255,.78); border:1px solid #d7edf0; border-radius:14px; margin:0 0 .8em; padding:.95em 1.1em; }
.alumnus h2 { color:#123047; font-family:Georgia,"Times New Roman",serif; font-size:1.2em; margin:0 0 .3em; }
.alumnus p { line-height:1.5; margin:0; }
</style>

<div class="team-shell">
<p class="alumni-intro">Former members of the Manglik Lab and where they went next.</p>

{% for author in site.data.authors %}
{% assign member = author[1] %}
{% if member.member %}
{% unless member.current %}
<div class="alumnus">
<h2>{% include member-name.html person=member %}</h2>
{% if member.bio %}
<p><strong>{{ member.bio }}</strong>{% if member.start %} ({{ member.start }}{% if member.end %}&ndash;{{ member.end }}{% endif %}){% elsif member.end %} (until {{ member.end }}){% endif %}{% if member.next %}<br>Next: {{ member.next }}{% endif %}</p>
{% endif %}
</div>
{% endunless %}
{% endif %}
{% endfor %}
</div>
