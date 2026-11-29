`pb_data` contient les bases SQLite de l'instance, leurs enregistrements et les fichiers locaux gérés par PocketBase. On y retrouve donc l'état qui change pendant l'utilisation, avec éventuellement des comptes, des pièces jointes et des réglages à protéger. Ce dossier sert à l'exploitation locale et reste exclu de Git.

`pb_migrations` contient les scripts qui font évoluer le schéma. Dans ce projet, ils créent d'abord le catalogue puis les emprunts, puisque les emprunts référencent un équipement. Les migrations sont versionnées pour qu'une autre personne puisse reconstruire les collections et leurs règles sur une base neuve.

Pour refaire une instance vide, suivez [Reproduire le projet](Reproduire-le-projet). Pour retrouver les fiches d'une instance précise, suivez [Sauvegarder et restaurer](Sauvegarder-et-restaurer). Voir [PocketBase JavaScript migrations](https://pocketbase.io/docs/js-migrations/).
