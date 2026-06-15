---
name: assoconnect-sources
description: URLs and structure of AssoConnect's product/news sources for monthly competitive watch
metadata:
  type: reference
---

Sources clés pour la veille AssoConnect :

- **Changelog officiel (LE plus important) :** https://product.assoconnect.com/ — page "Evolutions". Chaque nouveauté = article daté `/articles/{id}-{slug}`. C'est la source primaire pour les releases datées.
- **Roadmap :** https://product.assoconnect.com/page/401982-roadmap — features à venir par mois/trimestre. Non daté précisément, à traiter comme "signaux faibles".
- **Blog :** https://www.assoconnect.com/blog — surtout du contenu SEO/éducatif (gestion asso, compta, droit), PEU de nouveautés produit. Faible valeur pour la veille feature.
- **Centre d'aide :** https://help.assoconnect.com/hc/fr — les timestamps de MAJ d'articles peuvent signaler de nouvelles capacités.
- **Pages produit :** https://www.assoconnect.com/ (ex: /paiements/tap-to-pay/, /notes-de-frais/).

Pièges / faux positifs déjà rencontrés :
- WebSearch confond souvent les dates : il a daté l'acquisition team.blue et le Tap to Pay en "2026" alors que ce sont des events de 2025. TOUJOURS vérifier la date à la source primaire.
- `https://www.assoconnect.com/nouveautes` → 404, n'existe pas.
- Le changelog product.assoconnect.com se rend en JS : WebFetch n'extrait pas la liste, il faut fetch chaque article individuellement (URL trouvée via WebSearch sur le domaine).
