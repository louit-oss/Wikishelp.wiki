# VLC Media Player : Guide d'installation et astuces avancées

<img width="600" height="400" alt="images" src="https://github.com/user-attachments/assets/b223d20f-42d1-4d56-89f2-d2aa27b5edcd" />

**VLC Media Player** est un lecteur multimédia complet, gratuit et open-source. Contrairement à d'autres lecteurs, il intègre nativement la quasi-totalité des codecs audio et vidéo existants, ce qui lui permet de lire absolument tous les formats de fichiers (MKV, MP4, AVI, FLAC, MP3...) sans nécessiter l'installation de modules tiers.

---

## 1. Installation propre (Sécurisée et sans Adware)

Beaucoup de sites tiers profitent de la popularité de VLC pour intégrer des logiciels publicitaires (adwares) ou des virus dans l'installateur. Il est crucial de suivre la procédure officielle.

### Procédure d'installation :
1. Se rendre exclusivement sur le site officiel de l'éditeur : [videolan.org](https://www.videolan.org).
2. Cliquer sur le bouton bleu **Télécharger VLC**. Le site détecte automatiquement si le PC est sous Windows, macOS ou Linux.
3. Une fois le fichier exécutable (`.exe`) téléchargé, double-cliquer dessus pour lancer l'installation.
4. Sélectionner la langue (Français) et cliquer sur **Suivant**.
5. À l'étape "Sélection des composants", laisser les options par défaut cochées (cela associe automatiquement les fichiers vidéo à VLC) et valider.
6. Cliquer sur **Installer**, puis sur **Fermer** une fois le processus terminé.

---

## 2. Astuce 1 : Augmenter le volume au-delà de 100%

Parfois, le fichier vidéo d'un film ou d'un cours enregistré possède un son d'origine très faible, même avec le volume de Windows au maximum. VLC permet de forcer le gain audio de manière logicielle.

### Procédure :
1. Ouvrir VLC Media Player.
2. Dans le menu supérieur, aller dans **Outils** > **Préférences** (ou utiliser le raccourci `Ctrl + P`).
3. En bas à gauche de la fenêtre, dans la section *Afficher les paramètres*, cocher la case **Tous** (au lieu de *Simples*).
4. Dans la colonne de gauche, dérouler le menu **Interface** puis cliquer sur **Interfaces principales**.
5. Cliquer ensuite sur **Qt**.
6. Dans la partie droite, faire défiler les options jusqu'à trouver **Volume maximal affiché**.
7. Remplacer la valeur `125` par **`200`** ou **`300`** (le maximum conseillé pour éviter de saturer les haut-parleurs).
8. Cliquer sur **Enregistrer** et redémarrer VLC.

> [!TIP]
> Désormais, la molette de la souris ou la touche `Flèche Haut` permettra de monter le son jusqu'à 300% directement dans le lecteur.

---

## 3. Astuce 2 : Réparer une vidéo corrompue ou partiellement téléchargée

Si un fichier vidéo (notamment au format `.avi`) a été mal téléchargé ou provient d'une clé USB défectueuse, son index peut être brisé, rendant la lecture impossible ou provoquant des freezes. VLC intègre un outil de reconstruction d'index en temps réel.

### Procédure :
1. Aller dans **Outils** > **Préférences** (`Ctrl + P`).
2. Cliquer sur l'onglet **Entrée / Codecs** en haut.
3. Descendre à la section **Fichiers**.
4. À la ligne *Fichier AVI endommagé ou incomplet*, cliquer sur le menu déroulant qui affiche *Demander l'action*.
5. Sélectionner **Toujours réparer**.
6. Cliquer sur **Enregistrer**.

### Résultat :
La prochaine fois qu'une vidéo endommagée sera ouverte, VLC va reconstruire temporairement l'index du fichier en mémoire de manière transparente. La vidéo se lancera instantanément et sans coupure.