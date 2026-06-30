
# Htop : Le gestionnaire des tâches interactif en ligne de commande

**Htop** est un utilitaire de surveillance système en temps réel pour Linux. Il s'exécute directement dans le terminal et remplace très avantageusement la commande classique `top`. Avec son interface colorée et interactive, il permet de visualiser instantanément la charge de chaque cœur du processeur (CPU), l'utilisation de la mémoire vive (RAM) et de gérer les processus en cours d'exécution.

---

## 1. Installation de Htop

Sur la majorité des distributions Linux, `htop` n'est pas installé par défaut, mais il est présent dans les dépôts officiels.

### Procédure d'installation :
* **Sur Ubuntu / Debian / Linux Mint :**
  ```bash
  sudo apt update && sudo apt install htop

* ****Sur Fedora**** 
<img width="223" height="223" alt="images" src="https://github.com/user-attachments/assets/fa7b7320-d6e7-4725-b473-5ff5fc3cb6b2" />

```bash
sudo dnf install htop
```
* **Sur Arch Linux** 
<img width="400" height="132" alt="Archlinux-logo-standard-version" src="https://github.com/user-attachments/assets/b77cb887-42cc-4cd3-9bff-5092c71105d2" />

```bash
sudo pacman -S htop
```

Pour le lancer, il suffit de taper simplement son nom dans le terminal :
```bash
htop
```
## 2. Comment lire l'interface de Htop ?

L'écran de Htop est divisé en trois sections principales :

### 1. La partie supérieure (Le tableau de bord) :

* ****Chiffres 1, 2, 3, 4...**** : Représentent chaque cœur de votre processeur. Une barre colorée indique leur niveau de charge.

* ****Mem**** : L'utilisation de la mémoire RAM.

* ****Swp**** : L'utilisation de la partition d'échange (Swap) sur le disque.

### 2. La partie centrale (La liste des processus) :

* Liste en temps réel tous les logiciels, scripts et services qui tournent sur la machine.

* Les colonnes importantes : ``PID`` (l'identifiant unique du programme), ``USER`` (qui l'a lancé) et ``%CPU`` / ``%MEM`` (ce que le programme consomme).

### 3. La partie inférieure (Le menu de commandes) :

* Affiche les raccourcis clavier (touches F1 à F10) pour interagir avec l'outil.
## 3. Les fonctionnalités clés (Raccourcis indispensables)

Htop n'est pas juste un écran de surveillance, il permet d'agir sur le système grâce à des raccourcis clavier :

* ``F6`` (Trier) : Permet de classer instantanément les processus. Très utile pour trier par %MEM ou %CPU afin de repérer immédiatement quelle application fait ramer l'ordinateur.

* ``F3`` ou ``/`` (Rechercher) : Permet de taper le nom d'un logiciel (par exemple firefox ou apache) pour le trouver directement dans la liste sans scroller.

* ``F9`` (Tuer / Kill un processus) : C'est la fonction de dépannage ultime. Si un logiciel est totalement gelé ou buggué :

  1.Sélectionnez-le dans la liste avec les flèches du clavier.

  2.Appuyez sur F9.

 3. Choisissez le signal 15 (SIGTERM) pour une fermeture propre, ou 9 (SIGKILL) pour forcer l'arrêt immédiat du programme récalcitrant.

* ``F10`` ou ``q`` (Quitter) : Permet de fermer Htop et de revenir au terminal classique.