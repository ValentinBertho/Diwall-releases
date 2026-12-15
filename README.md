# Diwall — téléchargements

Ce dépôt ne contient que les **versions publiées de Diwall** : l'exe portable
Windows et le fichier d'empreintes `SHA256SUMS`. Elles sont produites et
publiées automatiquement par la chaîne de compilation du projet, à chaque
version (tag `vX.Y.Z`). Aucun fichier n'y est déposé à la main.

**Télécharger la dernière version : [Releases → Latest](https://github.com/ValentinBertho/Diwall-releases/releases/latest)**

Site du projet, guide et politique de confidentialité :
<https://site-production-33e8e394.up.railway.app>

## Qu'est-ce que Diwall ?

Un outil Windows portable (un seul exe, sans installation) qui répond à :
« Qu'est-ce qui a changé sur mon PC, et est-ce que c'est normal ? ».
Diwall n'envoie aucune donnée et ne modifie rien sans votre accord.

## Vérifier le fichier téléchargé

Chaque release joint `SHA256SUMS`. Dans PowerShell, dans le dossier du
téléchargement :

```powershell
Get-FileHash .\diwall-*-windows-x64.exe -Algorithm SHA256
```

L'empreinte affichée doit être identique à celle de `SHA256SUMS`. Sinon,
supprimez le fichier.

## Avertissement SmartScreen

Tant que l'exe n'est pas signé par un certificat de code, Windows peut afficher
« Windows a protégé votre ordinateur ». Après avoir vérifié l'empreinte :
**Informations complémentaires**, puis **Exécuter quand même**.

## Signaler une erreur de verdict

Depuis Diwall : volet de détail de l'élément, « Signaler une erreur ». Le
formulaire pré-rempli s'ouvre dans les [tickets de ce dépôt](https://github.com/ValentinBertho/Diwall-releases/issues/new?template=contestation.yml)
(compte GitHub nécessaire). Les tickets sont **publics** : n'y joignez aucune
donnée personnelle (nom d'utilisateur, chemins de fichiers, captures du
bureau).

---

# Diwall — downloads

This repository only holds **published Diwall releases**: the portable Windows
exe and the `SHA256SUMS` checksum file, built and published automatically by
the project's build pipeline for each version. Nothing is uploaded by hand.

**Download the latest version: [Releases → Latest](https://github.com/ValentinBertho/Diwall-releases/releases/latest)**

Verify the download with `Get-FileHash .\diwall-*-windows-x64.exe -Algorithm SHA256`
and compare it with `SHA256SUMS`. If SmartScreen warns about an unsigned app:
**More info**, then **Run anyway**, after checking the checksum.
