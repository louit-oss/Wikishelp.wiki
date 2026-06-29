# 🐧 Nettoyer le cache et libérer de l'espace disque (Commandes APT)

Sur les distributions basées sur **Debian** ou **Ubuntu**, le gestionnaire de paquets **APT** télécharge et conserve en mémoire une copie de tous les fichiers d'installation (`.deb`) lors des mises à jour. Au fil du temps, ces fichiers obsolètes s'accumulent et peuvent saturer le disque dur. 

Cette fiche technique explique comment purger proprement ces fichiers temporaires et supprimer les résidus de logiciels inutilisés via le terminal.

---

## 1. Supprimer les dépendances obsolètes (`apt autoremove`)

Lorsque l'on installe un logiciel sous Linux, APT télécharge automatiquement d'autres composants nécessaires à son fonctionnement (appelés "dépendances"). Si l'on désinstalle le logiciel principal plus tard, Windows ou macOS laissent souvent ces dépendances traîner. Sous Linux, une commande permet de les balayer d'un coup.

### Procédure :
1. Ouvrir un terminal (`Ctrl + Alt + T`).
2. Saisir la commande suivante pour analyser et supprimer les paquets devenus inutiles (notamment les anciens noyaux Linux obsolètes) :
   ```bash
   sudo apt autoremove --purge