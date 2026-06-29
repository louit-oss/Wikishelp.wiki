# Réparer l'image système et les fichiers corrompus (DISM et SFC)

Ce guide décrit la procédure pour exécuter le doublé d'outils **DISM** et **SFC**. Ce combo constitue la méthode de maintenance officielle la plus efficace pour restaurer la stabilité de Windows lorsque le système d'exploitation présente des dysfonctionnements inexpliqués.

## 1. Contexte et Symptômes

Lorsque des fichiers essentiels de Windows sont modifiés de manière incorrecte, endommagés par un logiciel malveillant ou corrompus après une mise à jour instable, le comportement du système devient erratique :
* Le menu Démarrer ou la barre des tâches refusent de s'ouvrir ou se figent régulièrement.
* Apparition d'écrans bleus d'erreur (BSOD) intermittents.
* Impossible de lancer les paramètres système ou certaines applications natives de Windows.

## 2. La Procédure standard de réparation

Il est fortement recommandé d'exécuter **DISM en premier**, car cet outil répare l'image locale de Windows qui sert de référence. Ensuite, **SFC** utilise cette image propre pour corriger les fichiers du PC.

### Étape 1 : Réparation de l'image système avec DISM
1. Ouvrir l'**Invite de commandes** en tant qu'**administrateur**.
2. Saisir la commande suivante, puis valider avec **Entrée** :
   ```cmd
   dism /online /cleanup-image /restorehealth