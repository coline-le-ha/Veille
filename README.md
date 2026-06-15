# Veille concurrentielle — HelloAsso

Base de connaissances et archives de la **veille concurrentielle mensuelle** d'HelloAsso, alimentée par 6 agents de veille spécialisés (un par concurrent).

## Dispositif

Une tâche planifiée (`veille-concurrentielle-mensuelle`) s'exécute **le 1er de chaque mois à 9h07**. Elle lance en parallèle les 6 agents de veille, chacun produisant un rapport sur les nouveautés produit du mois écoulé, puis compile un **rapport consolidé** archivé dans [`rapports/`](rapports/).

## Concurrents suivis

| Agent | Concurrent | Site |
|---|---|---|
| `weezevent-feature-watcher` | Weezevent | https://weezevent.com/fr/ |
| `assoconnect-feature-watcher` | AssoConnect | https://www.assoconnect.com/ |
| `luma-feature-watcher` | Luma | https://lu.ma/ |
| `eventbrite-feature-watcher` | Eventbrite | https://www.eventbrite.fr/ |
| `billetweb-feature-watcher` | Billetweb | https://www.billetweb.fr/ |
| `yurplan-feature-watcher` | Yurplan | https://www.yurplan.com/ |

## Structure du repo

- `*-feature-watcher/` — mémoire persistante de chaque agent : sources de référence, baseline des fonctionnalités existantes, releases déjà identifiées. Mise à jour automatiquement à chaque exécution pour fiabiliser et accélérer les rapports suivants.
- `rapports/` — rapports consolidés mensuels archivés (format `YYYY-MM.md`).

## Angle d'analyse

Chaque rapport évalue la **pertinence pour HelloAsso** (Faible / Moyenne / Élevée) avec une attention particulière sur :
- le terrain associatif (dons, reçus fiscaux, adhésions, conformité) ;
- la billetterie directe sans intermédiaire ;
- la relation adhérents / donateurs.
