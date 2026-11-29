Ce guide libère l'application du port 8090 lorsqu'un autre service l'occupe.

1. Arrêtez l'instance dans son terminal avec **Ctrl+C** si elle tourne.
2. Depuis `5sh-tp4/pocketbase`, lancez la commande :

   ```powershell
   .\pocketbase.exe serve --http=127.0.0.1:8091
   ```

3. Ouvrez <http://127.0.0.1:8091/_/>. Vérifiez que le catalogue est toujours présent.
4. Remplacez aussi le port dans les URL des appels de test. Pour revenir au port initial, arrêtez le serveur puis relancez `serve` sans option.

Consultez la page [Commandes](Commandes) pour les options de démarrage.
