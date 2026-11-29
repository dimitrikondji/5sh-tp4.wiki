| Collection | List | View | Create | Update | Delete |
|---|---|---|---|---|---|
| `equipements` | Vide | Vide | Verrouillée | Verrouillée | Verrouillée |
| `emprunts` | Propriétaire | Propriétaire | Propriétaire | Verrouillée | Verrouillée |
| `users` | Compte courant | Compte courant | Vide | Compte courant | Compte courant |

L'expression **Propriétaire** est identique pour les trois opérations concernées sur les emprunts.

```text
emprunteur = @request.auth.id && @request.auth.id != ""
```

**Compte courant** correspond à `id = @request.auth.id` sur la collection `users` livrée par le binaire. La création de compte y est ouverte par défaut. Pour un usage au laboratoire, une équipe devrait décider séparément comment gérer les inscriptions. Une session de super-utilisateur contourne les règles de cette table.

Voir [Application des règles](Application-des-regles) pour le comportement des trois états.
