# 💾 CrystalDiskInfo : Surveiller la santé de son disque dur (HDD/SSD)

<img width="270" height="200" alt="images" src="https://github.com/user-attachments/assets/afd2eb00-71cb-4091-8d63-ab0edb29444c" />

**CrystalDiskInfo** est un utilitaire gratuit de diagnostic pour Windows. Il permet de lire en temps réel les données de santé internes de tes disques durs (HDD) et disques flash (SSD) grâce à la technologie **S.M.A.R.T.** (Self-Monitoring, Analysis and Reporting Technology). C'est l'outil indispensable pour anticiper une panne matérielle et éviter la perte définitive de ses données.

---

## 1. Téléchargement et Installation Sécurisée

Pour éviter les sites publicitaires malveillants, il faut télécharger l'édition standard directement depuis le site de l'éditeur.

### Procédure :
1. Se rendre sur le site officiel : [crystalmark.info](https://crystalmark.info/).
2. Aller dans la section **Download**.
3. Rechercher **CrystalDiskInfo** et choisir l'édition **Standard Edition** (cliquer sur le bouton *Installer* ou *Zip*).
4. Une fois le fichier téléchargé, lancer l'installation en acceptant la licence, puis cliquer sur **Suivant** jusqu'à la fin.
5. Cocher "Lancer CrystalDiskInfo" et cliquer sur **Terminer**.

---

## 2. Comment lire les résultats ? (L'état de santé)

Dès l'ouverture, le logiciel affiche une vue d'ensemble très simple avec un code couleur. Si tu as plusieurs disques connectés, tu peux basculer de l'un à l'autre via les onglets tout en haut de la fenêtre.

Voici la signification des trois états possibles :

### 🟢 État : CORRECT (Bleu ou Vert)
* **Signification :** Le disque fonctionne parfaitement. Toutes les sondes internes sont au vert.
* **Action requise :** Aucune. Tu peux continuer à utiliser ton PC normalement (pense tout de même à faire des sauvegardes régulières).
<img width="325" height="255" alt="vert" src="https://github.com/user-attachments/assets/ad994ed9-4274-47b0-adcd-218f33325bf9" />


### 🟡 État : PRUDENCE (Jaune)
* **Signification :** Le logiciel a détecté les premiers signes de fatigue ou des secteurs défectueux réalloués (souvent sur les disques durs physiques HDD). Le disque fonctionne encore, mais il commence à s'user dangereusement.
* **Action requise :** **Urgence modérée.** Il faut immédiatement sauvegarder tes fichiers les plus importants (photos, documents) sur un support externe ou sur le cloud. Le disque peut lâcher dans deux semaines comme dans six mois.
<img width="300" height="250" alt="jaune" src="https://github.com/user-attachments/assets/cc17260d-3173-40e5-a888-56a509fc3f5c" />


### 🔴 État : MAUVAIS (Rouge)
* **Signification :** Le disque est en train de mourir ou a atteint sa limite de fin de vie (notamment le taux d'usure des cellules sur un SSD). Les pannes, freezes de Windows ou pertes de fichiers sont imminents.
* **Action requise :** **Urgence absolue !** Arrête d'installer des logiciels ou de solliciter le disque. Copie immédiatement tes données vitales vers un autre support sain. Ne fais plus confiance à ce disque, il doit être remplacé au plus vite.
<img width="357" height="351" alt="rouge" src="https://github.com/user-attachments/assets/3b4b133d-2230-4cbf-bb2e-780dd15f2937" />


---

## 3. Les autres indicateurs importants à surveiller

En plus de l'état général, jette un coup d'œil à ces deux informations au centre de l'écran :

* **Température :** Un disque dur doit idéalement rester sous les 45°C. Un SSD NVMe peut monter un peu plus haut (50-60°C), mais s'il s'affiche en rouge, cela signifie que ton PC surchauffe (poussière dans les ventilateurs ou manque de dissipateur thermique).
* **Nombre d'allumages & Heures de fonctionnement :** Cela te donne l'âge réel du disque. Pratique si tu achètes un ordinateur d'occasion pour vérifier si le vendeur a beaucoup utilisé le PC !
