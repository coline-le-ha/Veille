---
name: reference-eventbrite-sources
description: URLs des sources de veille Eventbrite (produit, blog, roadmap, changelog) et leur fiabilité d'accès
metadata:
  type: reference
---

Sources de veille Eventbrite, par utilité observée (juin 2026) :

- https://www.eventbrite.com/product-updates/ — **source principale**, datée au jour près, liste les features "live". Très fiable.
- https://www.eventbrite.fr/product-updates/ — équivalent FR ; confirme la dispo France/Europe. Les mêmes items que .com apparaissent en français.
- https://www.eventbrite.com/product-updates/roadmap-2026/ — roadmap annuelle, items "teased" non datés.
- https://www.eventbrite.com/blog/whats-next-at-eventbrite/ — billet de fond/direction produit.
- https://www.eventbrite.com/blog/product-updates/ — blog updates ; **a renvoyé HTTP 500** lors du fetch du 2026-06-15 (intermittent, réessayer).
- https://www.eventbrite.com/platform/docs/changelog — changelog API dev ; fetch n'a pas renvoyé de contenu utile (page JS-rendue ?). À retenter via navigateur si besoin dev.
- https://investor.eventbrite.com/press-releases/ — communiqués investisseurs.
- Secondaires : visualping.io (alertes de changement), distillintelligence.com/news/eventbrite.

Cadence : Eventbrite publie ~plusieurs items par mois sur /product-updates/ depuis l'acquisition (annonce "23+ features depuis avril 2026"). Items datés au jour précis.
