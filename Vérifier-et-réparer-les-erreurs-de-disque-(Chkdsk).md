# Vérifier et réparer les erreurs de système de fichiers (Commande CHKDSK)

Cette fiche technique explique comment utiliser l'utilitaire système **CHKDSK** (Check Disk) sous Windows. Cette commande permet d'analyser l'intégrité d'un disque dur ou d'un SSD, de réparer les erreurs logiques et de tenter la récupération de données sur les secteurs défectueux.

## 1. Contexte et Symptômes

Le système de fichiers d'un disque peut se corrompre à la suite d'une coupure de courant, d'un arrêt brutal du PC ou d'une usure matérielle. Les symptômes les plus fréquents sont :
* Ralentissements extrêmes et inexpliqués du système lors de l'ouverture de fichiers.
* Disparition soudaine de fichiers ou dossiers, ou erreurs d'accès (lecture/écriture impossible).
* Windows qui boucle sur l'écran de démarrage ou qui lance une analyse automatique à chaque démarrage.

## 2. La Solution : La commande CHKDSK avancée

L'exécution de cette commande nécessite des privilèges d'administrateur car elle interagit directement avec la structure physique et logique du disque de stockage.

### Procédure étape par étape

1. Ouvrir le menu Démarrer et taper `cmd` (Invite de commandes).
2. Faire un clic droit sur **Invite de commandes** et sélectionner **Exécuter en tant qu'administrateur**.
3. Saisir précisément la commande suivante pour analyser et réparer le disque principal (`C:`) :
   ```cmd
   chkdsk c: /f /r

<img width="641" height="396" alt="images" src="https://github.com/user-attachments/assets/cec8a26a-94f7-4496-876b-a0e98133887d" />

[!IMPORTANT]
Planification au redémarrage : Le disque ``C:`` étant utilisé par Windows en temps réel, l'invite de commandes affichera un message indiquant que le volume est verrouillé. Elle demandera s'il faut planifier la vérification au prochain redémarrage. Taper ``O`` (pour Oui) puis appuyer sur Entrée. Redémarrer ensuite l'ordinateur. L'analyse peut durer de plusieurs minutes à quelques heures selon la taille et l'état du disque.
