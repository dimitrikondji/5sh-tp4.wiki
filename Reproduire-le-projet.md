Repartez d'un clone dans un nouveau dossier. Pour contrôler la reproductibilité, utilisez PocketBase 0.40.6 et un dossier de données neuf. Copiez seulement l'exécutable dans `pocketbase/` si vous l'avez déjà.

```powershell
Set-Location .\5sh-tp4\pocketbase
.\pocketbase.exe migrate up
.\pocketbase.exe serve --http=127.0.0.1:8091
```

Créez le compte d'administration de cette nouvelle instance et vérifiez que `equipements` et `emprunts` apparaissent dans la console. Les collections commencent vides. Contrôlez qu'il est possible d'y ajouter un équipement en suivant [Premiers pas](Premiers-pas).

Après une modification de collection, vérifiez les migrations produites et incluez-les dans Git. Avant le commit, utilisez `git status --short` pour confirmer que les fichiers de `pb_data` sont exclus. Voir [Données et migrations](Donnees-et-migrations).
