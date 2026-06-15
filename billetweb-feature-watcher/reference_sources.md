---
name: reference-sources
description: URLs and structure of Billetweb's product, blog and news sources for the monthly feature watch
metadata:
  type: reference
---

Billetweb sources for competitive monitoring (verified 2026-06-15):

- Home (FR): https://www.billetweb.fr/ → redirects 302 to https://www.billetweb.fr/fr-fr/
- Product/solution pages: /fr-fr/billetterie, /fr-fr/cashless, /fr-fr/controle-dacces, /fr-fr/crm, /fr-fr/tarifs
- Use-case pages by event type: festival, salons-et-expositions, clubs-sportifs, concerts-spectacles, manifestations-sportives, parc-musee, theatre, lotos, etc.
- **Blog (primary news source):** https://blog.billetweb.fr/ → 302 to https://www.billetweb.fr/blog.php (index). Individual articles resolve at https://blog.billetweb.fr/<slug> (e.g. /visuel-billet). NOTE: the homepage `?page=<slug>` form drops the param on redirect and lands on the homepage — use the blog.billetweb.fr/<slug> host form instead.

No dedicated public changelog / release-notes page found. The blog is the closest thing to a "Nouveautés" feed but is mostly content marketing, not product release notes.

Blog cadence: roughly 1-3 articles/month, mixing "Fonctionnalités", "Sport", "Actualités", "Festivals" categories. Product features are usually discussed pedagogically inside marketing articles rather than announced as dated releases.

Related: [[baseline-features]]
