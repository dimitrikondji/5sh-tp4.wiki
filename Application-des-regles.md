PocketBase évalue la règle de l'opération visée. Les super-utilisateurs ont des droits d'administration sur toutes les collections.

- **Verrouillée** (`null`) donne l'accès aux super-utilisateurs. La modification d'un emprunt par Alice a renvoyé `403` même si le prêt lui appartenait.
- **Vide** (chaîne vide) autorise la requête publique. Le catalogue a renvoyé un résultat sans jeton.
- **Expression** filtre les fiches ou contrôle l'opération selon le contexte. Alice a vu son emprunt. Bilal a reçu une liste vide avec `200`. Pour le même emprunt demandé directement par identifiant, Bilal a reçu `404`. La création au nom d'Alice avec le jeton de Bilal a reçu `400`.

Un statut `200` sur une liste confirme que la requête a abouti. Le nombre d'éléments indique ce que le compte a pu voir. Un `404` sur le détail ne permet pas de déterminer si la fiche existe avec un autre compte.

Voir [Vérifier avec deux comptes](Tester-les-acces) et [API rules and filters](https://pocketbase.io/docs/api-rules-and-filters/).
