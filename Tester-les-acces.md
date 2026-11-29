Créez dans la console deux comptes dans `users`, `alice@example.test` et `bilal@example.test`, avec des mots de passe de test. Préparez un équipement à l'aide du [tutoriel](Premiers-pas). Utilisez PowerShell 7 dans un second terminal.

## Ouvrir les deux sessions

```powershell
$api = 'http://127.0.0.1:8090/api/collections'
function Connecter-Compte($courriel) {
    $motDePasse = Read-Host "Mot de passe de $courriel" -MaskInput
    $corps = @{ identity = $courriel; password = $motDePasse } | ConvertTo-Json
    Invoke-RestMethod "$api/users/auth-with-password" -Method Post -ContentType 'application/json' -Body $corps
}
$alice = Connecter-Compte 'alice@example.test'
$bilal = Connecter-Compte 'bilal@example.test'
$aliceEntete = @{ Authorization = $alice.token }
$bilalEntete = @{ Authorization = $bilal.token }
```

## Créer et consulter un emprunt

```powershell
$equipements = Invoke-RestMethod "$api/equipements/records"
$equipement = $equipements.items | Where-Object code -eq 'LAB-001' | Select-Object -First 1
if (-not $equipement) { throw 'Créez LAB-001 avant de poursuivre.' }
$url = "$api/emprunts/records"
$donnees = @{
    equipement = $equipement.id
    emprunteur = $alice.record.id
    retour_prevu = '2026-12-04 16:00:00.000Z'
} | ConvertTo-Json
$pret = Invoke-RestMethod $url -Method Post -Headers $aliceEntete -ContentType 'application/json' -Body $donnees

(Invoke-RestMethod $url -Headers $aliceEntete).totalItems
(Invoke-RestMethod $url -Headers $bilalEntete).totalItems
(Invoke-RestMethod $url).totalItems
(Invoke-WebRequest "$url/$($pret.id)" -Headers $bilalEntete -SkipHttpErrorCheck).StatusCode
(Invoke-WebRequest $url -Method Post -Headers $bilalEntete -ContentType 'application/json' -Body $donnees -SkipHttpErrorCheck).StatusCode
```

Sur une base de départ vide, comparez les sorties à `1`, `0`, `0`, `404` et `400`, dans cet ordre. Une seconde exécution crée un autre emprunt pour Alice et augmente son total. Chaque session doit être celle d'un compte `users`. Conservez uniquement les statuts et les réponses utiles dans vos notes.

Voir [Application des règles](Application-des-regles) pour interpréter les codes.
