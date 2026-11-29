| Commande depuis `pocketbase/` | Effet |
|---|---|
| `.\pocketbase.exe --version` | Affiche la version du binaire. |
| `.\pocketbase.exe serve` | Démarre sur `127.0.0.1:8090` et applique les migrations en attente. |
| `.\pocketbase.exe serve --http=127.0.0.1:8091` | Force une adresse d'écoute locale et un port donnés. |
| `.\pocketbase.exe migrate up` | Applique les migrations en attente sans lancer l'API. |
| `.\pocketbase.exe serve --dir=pb_data_essai` | Utilise un dossier de données différent. |
| `.\pocketbase.exe serve --help` | Affiche l'aide et les options du binaire local. |

Sur Linux et macOS, remplacez `.\pocketbase.exe` par `./pocketbase`. Voir [Changer le port](Changer-le-port) et [Reproduire le projet](Reproduire-le-projet).
