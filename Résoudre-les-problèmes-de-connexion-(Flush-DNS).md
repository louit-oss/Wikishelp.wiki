# Résoudre les problèmes de connexion (Flush DNS)

Cette fiche explique comment vider le cache DNS de Windows. C'est une manipulation classique et efficace lorsque la connexion internet fonctionne (la box est allumée) mais que certains sites web refusent subitement de se charger.

## 1. Contexte et Symptômes

Le cache DNS est une sorte d'annuaire que Windows garde en mémoire pour se souvenir de l'adresse des sites web déjà visités. Si le site change d'adresse ou si le cache est corrompu, la connexion échoue.
* Le navigateur affiche une erreur du type `DNS_PROBE_FINISHED_NXDOMAIN` ou "Impossible de trouver le serveur".
* Certains sites se chargent normalement, mais d'autres affichent une page blanche.

<img width="800" height="417" alt="google-chrome-dns-probe-finished-nxdomain-error" src="https://github.com/user-attachments/assets/7c1ace66-7efc-4d23-b55b-4726837124a5" />


## 2. La Solution : La commande ipconfig /flushdns

L'utilitaire de ligne de commande de Windows permet de vider cet annuaire obsolète pour forcer le système à demander les bonnes adresses toutes fraîches.

### Procédure étape par étape

1. Ouvrir le menu Démarrer et taper **cmd** (Invite de commandes).
2. Faire un clic droit sur "Invite de commandes" et choisir **Exécuter en tant qu'administrateur**.
3. Dans la fenêtre noire, taper exactement la commande suivante :
   ```cmd
   ipconfig /flushdns