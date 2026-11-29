À la fin de ce tutoriel, un multimètre apparaît dans le catalogue. Il faut Windows 11 x64, PowerShell et Git. Si le [démarrage rapide](https://github.com/dimitrikondji/5sh-tp4) est déjà terminé, passez à la création du multimètre.

## Installer et ouvrir la console

Dans PowerShell, partez d'un dossier de travail sans copie de ce dépôt.

```powershell
git clone https://github.com/dimitrikondji/5sh-tp4.git
Set-Location .\5sh-tp4\pocketbase
$archive = 'pocketbase_0.40.6_windows_amd64.zip'
Invoke-WebRequest "https://github.com/pocketbase/pocketbase/releases/download/v0.40.6/$archive" -OutFile $archive
Expand-Archive -Path $archive -DestinationPath . -Force
.\pocketbase.exe --version
.\pocketbase.exe serve
```

Ouvrez le lien de configuration du premier super-utilisateur affiché dans le terminal. Choisissez un courriel fictif et un mot de passe réservé à cet essai. Si la console affiche l'écran de connexion, utilisez le compte créé précédemment. Dans la barre latérale de la console, repérez `equipements` et `emprunts`. Les migrations créent ces collections au démarrage. La collection d'authentification `users` est également présente.

## Créer le premier équipement

1. Ouvrez `equipements` et utilisez **New record**.
2. Renseignez `nom` avec `Multimètre` et `code` avec `LAB-001`.
3. Enregistrez la fiche et vérifiez que le nom et le code s'affichent dans la liste.

![Console PocketBase montrant le multimètre LAB-001 dans la collection equipements](images/catalogue.png)

Pour créer un emprunt avec un compte normal, suivez [Tester les accès](Tester-les-acces). Les champs sont décrits dans le [modèle de données](Modele-de-donnees).
