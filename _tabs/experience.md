---
icon: fas fa-briefcase
order: 5
title: Experience
---

The long version of my work history. Titles, companies and dates are below; use the toggle to read the full descriptions.

<button type="button" class="exp-toggle" id="exp-toggle" aria-expanded="false" aria-controls="exp-root">Show full list</button>

<div id="exp-root" class="exp">
{% for group in site.data.experience %}
<h2 class="exp-heading">{{ group[0] | capitalize }}</h2>
{% for e in group[1] %}
<div class="exp-row">
  <div class="exp-title">
    <strong>{{ e.role }}</strong>
    <span class="exp-meta">{{ e.company }} · {{ e.dates }}</span>
  </div>
  <svg class="exp-flow" viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true">
    <path d="M0,38 C55,38 45,0 100,0 L100,100 C45,100 55,62 0,62 Z"></path>
  </svg>
  <div class="exp-desc" markdown="1">
{{ e.description }}
  </div>
</div>
{% endfor %}
{% endfor %}
</div>

<style>
.exp { --exp-ease: cubic-bezier(.22,.61,.36,1); }
.exp-toggle { margin: .5rem 0 1rem; padding: .4rem .9rem; border: 1px solid var(--main-border-color); border-radius: 999px; background: var(--card-bg); color: var(--link-color); cursor: pointer; font-size: .9rem; }
.exp-toggle:hover { border-color: var(--link-color); }
.exp-heading { margin-top: 2rem; }
.exp-row { display: grid; grid-template-columns: minmax(0,1fr); align-items: stretch; padding: .5rem 0; border-bottom: 1px solid var(--main-border-color); }
.exp-title { align-self: center; }
.exp-meta { display: block; color: var(--text-muted-color); font-size: .85rem; }
.exp-flow, .exp-desc { display: none; }
.exp.open .exp-row { grid-template-columns: minmax(0,2fr) 64px minmax(0,3fr); border-bottom: 0; padding: .75rem 0; }
.exp.open .exp-flow { display: block; width: 100%; height: 100%; min-height: 3rem; fill: var(--link-color); fill-opacity: .16; transform-origin: left center; clip-path: inset(0 100% 0 0); animation: exp-grow .9s var(--exp-ease) var(--exp-delay,0s) both; }
.exp.open .exp-desc { display: block; padding-left: .5rem; animation: exp-fade .8s var(--exp-ease) calc(var(--exp-delay,0s) + .25s) both; }
.exp-desc p:last-child { margin-bottom: 0; }
@keyframes exp-grow { 0% { clip-path: inset(0 100% 0 0); filter: blur(6px); opacity: 0; } 60% { opacity: 1; } 100% { clip-path: inset(0 0 0 0); filter: blur(0); opacity: 1; } }
@keyframes exp-fade { from { opacity: 0; transform: translateX(-12px); filter: blur(4px); } to { opacity: 1; transform: none; filter: blur(0); } }
@media (max-width: 767px) {
  .exp.open .exp-row { grid-template-columns: minmax(0,1fr); }
  .exp.open .exp-flow { display: none; }
  .exp.open .exp-desc { padding: .5rem 0 0 .75rem; border-left: 2px solid var(--link-color); margin-top: .5rem; }
}
@media (prefers-reduced-motion: reduce) { .exp.open .exp-flow, .exp.open .exp-desc { animation: none; } }
</style>

<script>
document.getElementById('exp-toggle').addEventListener('click', function () {
  var root = document.getElementById('exp-root');
  var rows = root.querySelectorAll('.exp-row');
  // Gaussian-weighted stagger: rows near the middle of the list lead, the ends follow.
  var mid = (rows.length - 1) / 2, sigma = Math.max(rows.length / 3, 1);
  rows.forEach(function (r, i) {
    var g = Math.exp(-Math.pow(i - mid, 2) / (2 * sigma * sigma));
    r.style.setProperty('--exp-delay', ((1 - g) * 0.6).toFixed(2) + 's');
  });
  var open = root.classList.toggle('open');
  this.setAttribute('aria-expanded', open);
  this.textContent = open ? 'Show titles only' : 'Show full list';
});
</script>
