
<img width="400" height="250" alt="bitlocker-managed-it-services" src="https://github.com/user-attachments/assets/8be802e7-d7b5-4d1a-911c-38b522b6403c" />

# BitLocker : Chiffrer ses disques et clés USB pour protéger ses données

**BitLocker** est l'outil de chiffrement de disque intégré nativement par Microsoft dans les versions **Windows Pro, Entreprise et Éducation**. Il permet de crypter l'intégralité d'un disque dur, d'un SSD ou d'une clé USB. Ainsi, si l'ordinateur ou la clé est volé, il est techniquement impossible d'accéder aux fichiers sans le mot de passe ou la clé de secours.

---

## 1. Prérequis importants

Avant de vous lancer, vérifiez ces deux éléments essentiels :
>[!WARNING]
>* **Version de Windows :** BitLocker n'est pas disponible sur l'édition *Windows Famille (Home)*.
* **La clé de récupération :** Lors de l'activation, Windows va générer une clé de secours (une suite de chiffres). **Il est impératif de la sauvegarder** (sur votre compte Microsoft, sur papier ou sur une autre clé USB). Si vous oubliez votre mot de passe et perdez cette clé, vos données seront définitivement perdues.

---

## 2. Tutoriel : Chiffrer une clé USB ou un disque externe (BitLocker To Go)

<img width="385" height="362" alt="Capture d&#39;écran 2026-06-30 100617" src="https://github.com/user-attachments/assets/f83633e5-58d7-4717-920d-fdc7d93054ec" />


C'est l'utilisation la plus courante et la plus simple pour sécuriser ses fichiers nomades.

### Procédure étape par étape :
1. Brancher la clé USB ou le disque externe sur le PC.
2. Ouvrir l'**Explorateur de fichiers** (`Touche Windows + E`) et aller dans "Ce PC".
3. Faire un clic droit sur le lecteur à sécuriser et sélectionner **Activer BitLocker**.
<img width="619" height="363" alt="Capture d&#39;écran 2026-06-30 100847" src="https://github.com/user-attachments/assets/8e6725f0-555d-45cc-86bb-2649d508fe0b" />

4. Cocher la case **Utiliser un mot de passe pour déverrouiller le lecteur**.
5. Saisir un mot de passe fort (mélangeant majuscules, minuscules, chiffres et symboles) et cliquer sur **Suivant**.
6. Choisir le mode de sauvegarde de votre clé de récupération (l'option *Enregistrer sur votre compte Microsoft* ou *Imprimer la clé de récupération* est recommandée) puis cliquer sur **Suivant**.
7. Sélectionner **Chiffrer l'espace disque utilisé uniquement** (plus rapide pour les nouveaux supports) et cliquer sur **Suivant**.
8. Choisir **Mode compatible** (indispensable pour que la clé USB puisse être lue sur d'autres PC Windows) et cliquer sur **Suivant**.
9. Cliquer sur **Démarrer le chiffrement**.

> [!IMPORTANT]
> Ne débranchez surtout pas la clé USB pendant le processus de chiffrement. Une fois terminé, un petit cadenas apparaîtra sur l'icône de la clé dans l'explorateur.

---

## 3. Comment utiliser le lecteur chiffré au quotidien ?

L'utilisation reste très transparente une fois la configuration initiale faite.

* **Sur votre PC ou un autre ordinateur Windows :** Lorsque vous brancherez la clé USB, Windows affichera une notification et l'accès au disque sera bloqué (icône de cadenas fermé). En double-cliquant dessus, une fenêtre pop-up vous demandera votre mot de passe pour déverrouiller le contenu.
* **Retrait sécurisé :** Dès que vous débranchez la clé ou que vous éteignez le PC, le lecteur se reverrouille automatiquement de manière instantanée.