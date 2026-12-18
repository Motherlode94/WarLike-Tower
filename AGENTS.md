# Règles du dépôt — WarLike Tower

## Ce dépôt

Le centre d'administration des projets WarLike hébergés sur Cloudflare Pages : connexion réservée au propriétaire, état du dernier déploiement de chaque projet, relance d'un déploiement en échec. Une page statique et un worker (`_worker.js`) qui garde le secret Cloudflare côté serveur et pose lui-même la politique de sécurité.

## Avant de proposer un changement

```sh
node --check _worker.js
npm test
```

## Interdit ici

- Envoyer au navigateur, journaliser ou committer le jeton Cloudflare ; l'exposer dans une réponse d'erreur.
- Élargir ce que le worker peut faire : il lit l'état des projets autorisés et relance le dernier déploiement en échec, rien d'autre. Pas de suppression, pas de changement de configuration, pas de projet hors de la liste.
- Décider côté navigateur de qui est propriétaire : le rôle est vérifié côté serveur auprès de WarLike Server.
- Dire qu'une application « fonctionne » parce que son déploiement a réussi (WL-HONEST-001).
- Affaiblir la politique de sécurité posée par `_worker.js` (`script-src 'self'`, `style-src 'self'`, `frame-ancestors 'none'`) ; écrire un script ou un style dans la page (WL-WEB-004).
- Appeler l'API Cloudflare réelle depuis un test : les tests utilisent des doublures.

## Autorisations

- Travail sur branche dédiée ; cinq pull requests ouvertes au plus (WL-PR-005).
- Ouvrir une PR, fusionner, modifier `main`, déployer, appliquer une migration ou toucher à Cloudflare : autorisation explicite du propriétaire (WL-PR-006).

## Règles communes

Ce dépôt suit la bible de production WarLike (dépôt `WarLike-Bible-`). Quand les capacités changent, le README et la version changent dans la même PR (WL-WORK-004).
