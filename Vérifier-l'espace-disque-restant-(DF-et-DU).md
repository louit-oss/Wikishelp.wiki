# 🐧 Vérifier l'espace disque restant et localiser les gros dossiers (Commandes DF et DU)

Sous Linux, lorsque le système ou le gestionnaire de paquets indique que le stockage est saturé, il est indispensable de savoir analyser rapidement l'espace disponible et identifier précisément quel fichier ou dossier monopolise les Gigaoctets (Go). 

Pour cela, on utilise le duo de commandes incontournables du terminal : **df** (Disk Free) et **du** (Disk Usage).

---

## 1. Connaître l'espace global disponible (`df`)

La commande `df` permet d'obtenir une vue d'ensemble de tous les disques durs, partitions et systèmes de fichiers montés sur la machine. 

Par défaut, elle affiche les tailles en blocs de 1 Ko, ce qui est illisible. On lui ajoute donc l'argument `-h` (pour *Human-readable*), qui convertit les données en Mo ou Go.

### Procédure :
1. Ouvrir un terminal (`Ctrl + Alt + T`).
2. Saisir la commande suivante et valider avec **Entrée** :
   ```bash
   df -h

### Comment lire le tableau de résultats ?

Le terminal va afficher plusieurs lignes. Celle qui nous intéresse le plus est généralement la ligne où la colonne _Monté_ sur (Mounted on) contient le symbole ``/`` (la racine du système, équivalent du ``C:`` sur Windows) :

* ****Sna/Taille (Size)**** : Capacité totale de la partition.

* ****Util. (Used)**** : Espace actuellement consommé.

* ****Dispo (Avail)**** : Espace restant exploitable.

* ****Uti% (Use%)**** : Pourcentage d'occupation. Si cette valeur frôle les 100%, le système risque de bloquer.

## 2. Traquer et localiser les dossiers trop lourds ``(du)``

Une fois que ``df`` vous a confirmé que le disque est plein, il faut trouver le coupable. C'est le rôle de ``du``, qui calcule la taille des fichiers et des répertoires.

Si on l'exécute seule, elle liste absolument tous les sous-dossiers du PC, ce qui sature l'écran. Il faut donc la paramétrer pour cibler intelligemment.

### La commande de diagnostic professionnelle :

Pour lister la taille des dossiers situés à la racine du PC sans descendre à l'infini dans les sous-dossiers, utilisez cette commande : 

``sudo du -sh /* 2>/dev/null``

### Signification des arguments :

* ``-s`` (_Summary_) : Affiche uniquement le total pour chaque dossier mentionné, au lieu de détailler chaque fichier un par un.

* ``-h`` (_Human-readable_) : Affiche les tailles en Mo ou Go (ex: 4,2G, 500M).

* ``/*`` : Demande d'analyser tous les dossiers situés à la racine du système.

* ``2>/dev/null`` : Masque les messages d'erreur agaçants liés aux fichiers système protégés que Linux vous interdit de lire (accès refusé).

>[!TIP]
Exemple concret : Si le terminal vous indique que ``/home`` prend 80 Go à lui tout seul, vous pouvez affiner votre recherche en vous déplaçant à l'intérieur : ``sudo du -sh /home/* 2>/dev/null``. Vous trouverez ainsi le compte utilisateur ou le dossier de téléchargement qui sature le PC.

## 3. Alternative moderne et visuelle : ``ncdu``

Si vous trouvez les commandes ``df`` et ``du`` trop austères, il existe un petit outil fantastique en mode texte mais interactif appelé ncdu (NCurses Disk Usage). Il analyse le disque et permet de naviguer dans les dossiers avec les flèches du clavier pour voir ce qui est lourd.

### Installation et utilisation
## 1. Installer l'outil (nécessite internet) : 
```bash
sudo apt install ncdu
```

## 2. Lancer l'analyse de la racine
```bash
sudo ncdu /
```
L'interface affiche un graphique en barres (``#``) trié du dossier le plus lourd au plus léger. Il vous suffit d'appuyer sur Entrée sur un dossier pour l'ouvrir et continuer votre inspection, ou sur ``d`` pour supprimer directement un fichier inutile. Pour quitter, appuyez sur ``q``.