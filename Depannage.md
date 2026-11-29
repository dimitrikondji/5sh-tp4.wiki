Ces messages proviennent des essais locaux sur PocketBase 0.40.6.

## Port déjà occupé

Le second processus s'arrête au démarrage. La première instance utilise déjà le port 8090.

```text
2026/11/28 22:10:40 listen tcp 127.0.0.1:8090: bind: address already in use
```

Arrêtez l'ancienne instance si elle est à vous ou suivez [Changer le port](Changer-le-port).

## Code d'inventaire utilisé deux fois

La collection refuse une nouvelle fiche ayant le même code unique.

```text
{"data": {"code": {"code": "validation_not_unique", "message": "Value must be unique."}}, "message": "Failed to create record.", "status": 400}
```

Ouvrez la fiche existante si le code désigne le même objet, ou attribuez un code libre si c'est un autre appareil. Voir [Modèle de données](Modele-de-donnees).

## Modification d'un emprunt interdite

Une requête de modification faite avec le jeton d'Alice reçoit un refus. L'opération Update est verrouillée.

```text
{"data": {}, "message": "Only superusers can perform this action.", "status": 403}
```

Pour corriger une fiche de test, utilisez la console d'administration. Pour comprendre les autorisations des comptes ordinaires, consultez [Règles d'accès](Regles-acces).
