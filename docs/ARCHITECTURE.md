# Architecture proposée

Statut : conception, pas d'implémentation.

Adopter un monolithe modulaire au départ. Éviter les microservices et dépendances prématurées. Les frontières ci-dessous sont logiques, indépendantes du choix de framework.

| Module | Responsabilité |
| --- | --- |
| country | Pays, langues, juridiction, configuration |
| catalog | Domaines, niveaux, fiches, taxonomie |
| sources | Références, droits, versions et provenance |
| editorial | Brouillons, relecture, publication, corrections |
| learning | Quiz, explications, progression |
| search | Index des contenus publiés |
| legal | Textes, articles, vigueur et relations entre versions |
| offline | Cache versionné des contenus publics |
| identity | Comptes facultatifs et rôles |
| admin | Interface de gestion des modules |

Flux : sources → fiches brouillon → revue → publication → quiz/recherche/cache. Les quiz référencent une version de fiche publiée. Le module éditorial contrôle les transitions ; le client ne peut pas s'attribuer un rôle de validation.

Le noyau ne contient pas de données propres au Congo. Les contenus portent un identifiant pays ISO 3166-1 alpha-2 (CG pour la République du Congo). Ne pas activer d'autre pays avant validation du pilote.

Choix d'hébergement, base et framework : ouverts. Évaluer coûts, accessibilité, sécurité, portabilité et fonctionnement sur réseau lent. Référence web : https://developer.chrome.com/docs/modern-web-guidance .


## Extension communautaire
Modules logiques contributions, votes, discussions, moderation et telegram_adapter. Identité OAuth à étudier ; séparation identifiants privés/publics, permissions serveur, unicité des votes, anti-abus, journal et droits. Import Telegram volontaire, provenance et déduplication, stockage contrôlé, aucun accès direct du bot à la publication. Panel minimal avant ouverture. Réutilisation EngageTrack à auditer ; aucun choix de pile arrêté.
