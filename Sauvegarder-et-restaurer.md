Ce guide utilise la fonction de sauvegarde de la console d'administration. Faites la restauration sur une instance de test, car elle remplace l'état de l'instance ciblée.

1. Dans la console source, ouvrez **Settings**, puis **Backups**.
2. Créez une sauvegarde manuelle avec un nom identifiable et téléchargez le ZIP.
3. Dans un dossier de test distinct, copiez l'exécutable PocketBase 0.40.6. Lancez-le sur le port 8092 avec `serve --http=127.0.0.1:8092` et créez un super-utilisateur temporaire.
4. Dans **Settings → Backups** de l'instance de test, téléversez le ZIP et lancez l'action de restauration de cette entrée. Attendez le redémarrage.
5. Ouvrez de nouveau la console de test. Connectez-vous avec le compte de la source, puisque la restauration a repris ses données. Vérifiez le catalogue puis retrouvez l'emprunt de test.
6. Gardez l'archive hors du dépôt Git. Elle contient les données de l'instance.

La page [Données et migrations](Donnees-et-migrations) explique quand utiliser une sauvegarde ou les migrations. Voir aussi [Going to production — Backup and restore](https://pocketbase.io/docs/going-to-production/#backup-and-restore).
