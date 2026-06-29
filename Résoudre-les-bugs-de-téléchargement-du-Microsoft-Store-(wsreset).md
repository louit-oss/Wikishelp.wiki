
<img width="200" height="200" alt="Microsoft_Store_Fluent_Design_icon_(2)" src="https://github.com/user-attachments/assets/6c37dc6f-ca03-4913-b7fe-18dba220e4df" />


# Résoudre les bugs de téléchargement du Microsoft Store (wsreset)

Cette fiche pratique explique comment vider et réinitialiser le cache de la boutique d'applications **Microsoft Store** sous Windows 10 et Windows 11. Cette manipulation résout la majorité des blocages liés aux téléchargements impossibles ou aux mises à jour d'applications qui restent figées.

## 1. Contexte et Symptômes

Le cache du Microsoft Store peut parfois accumuler des fichiers corrompus lors de son utilisation ou suite à une mise à jour système incomplète. Les symptômes les plus fréquents sont :
* Les applications restent bloquées indéfiniment sur "En attente" ou "Téléchargement en cours".
* La boutique affiche un code d'erreur générique (ex: `0x80073D05` ou `0x8024001E`).
* L'application Microsoft Store se ferme toute seule immédiatement après son ouverture (crash au démarrage).

## 2. La Solution : La commande WSReset.exe

Windows intègre un outil officiel en ligne de commande nommé **WSReset** (Windows Store Reset). Cet utilitaire permet de vider l'intégralité du cache de l'application sans supprimer les applications déjà installées ni modifier les paramètres du compte Microsoft de l'utilisateur.

### Procédure étape par étape

1. L'utilisateur doit fermer l'application Microsoft Store si celle-ci est actuellement ouverte.
2. Ouvrir le menu Démarrer de Windows ou appuyer sur le raccourci clavier **Touche Windows + R** pour ouvrir la boîte de dialogue "Exécuter".
3. Dans le champ de saisie, taper scrupuleusement la commande suivante :
   ```cmd
   wsreset.exe
