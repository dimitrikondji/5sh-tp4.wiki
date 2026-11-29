`equipements` et `emprunts` sont les deux collections métier. `users` est la collection d'authentification intégrée.

| Collection | Champ | Type | Contrainte |
|---|---|---|---|
| `equipements` | `nom` | Texte | Obligatoire |
| `equipements` | `code` | Texte | Obligatoire et unique |
| `emprunts` | `equipement` | Relation | Un équipement obligatoire |
| `emprunts` | `emprunteur` | Relation | Un utilisateur obligatoire |
| `emprunts` | `retour_prevu` | Date | Obligatoire |

```mermaid
erDiagram
    EQUIPEMENTS ||--o{ EMPRUNTS : concerne
    USERS ||--o{ EMPRUNTS : effectue
    EQUIPEMENTS {
        string id PK
        string nom
        string code UK
    }
    USERS {
        string id PK
    }
    EMPRUNTS {
        string id PK
        string equipement FK
        string emprunteur FK
        datetime retour_prevu
    }
```

Un équipement peut figurer dans plusieurs emprunts. L'unicité porte sur le code d'inventaire. Le modèle ne réserve pas le matériel par créneau. Voir [Règles d'accès](Regles-acces).
