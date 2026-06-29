# 🐧 Vérifier son adresse IP et tester la connexion réseau sous Linux

En administration système Linux, le diagnostic réseau est une compétence fondamentale. Que ce soit pour configurer un serveur ou résoudre une perte de connexion sur un poste de travail, cette fiche regroupe les commandes modernes indispensables pour identifier votre configuration IP et tester la connectivité.

---

## 1. Trouver son adresse IP (Locale et Publique)

La vieille commande `ifconfig` (du paquet *net-tools*) est aujourd'hui obsolète et souvent absente par défaut des distributions récentes. On utilise désormais la suite d'outils **`iproute2`**.

### A. Trouver l'adresse IP locale (sur le réseau privé)
Pour afficher les cartes réseau (interfaces) connectées à la machine et leurs adresses IP respectives :
1. Ouvrir un terminal (`Ctrl + Alt + T`).
2. Saisir la commande suivante :
   ```bash
   ip a

>[!NOTE]
ip a est le raccourci de ip address

### Comment décoder le résultat ?

* L'interface nommée ``lo`` est la boucle locale (``127.0.0.1``), elle sert aux tests internes de la machine.

* Vos vraies cartes réseau s'appellent généralement ``eth0`` / ``enp3s0`` (pour le câble Ethernet) ou ``wlan0`` / ``wlp2s0`` (pour le Wi-Fi).

* Repérez la ligne qui commence par ``inet`` juste sous votre carte active : l'adresse qui suit (par exemple ``192.168.1.45``) est votre IP locale

### B. Trouver l'adresse IP publique (sur Internet)

Pour connaître l'adresse IP sous laquelle votre box internet vous identifie à l'extérieur, il faut interroger un serveur public via le terminal :
```bash
curl ifconfig.me
```
>[!NOTE]
Si ``curl`` n'est pas installé, vous pouvez utiliser : ``wget -qO- ifconfig.me``.

## 2. Tester la connectivité réseau (``ping``)

La commande ``ping`` envoie de petits paquets de données (ICMP) à une adresse cible et mesure le temps de réponse (la latence). C'est le premier réflexe à avoir pour savoir où la connexion bloque.

>[!WARNING]
Spécificité Linux : Contrairement à Windows qui s'arrête après 4 paquets, sous Linux, la commande ping s'exécute à l'infini. Il faut impérativement ajouter l'argument -c pour définir un nombre de tentatives, ou l'arrêter manuellement en pressant Ctrl + C.

### Étape 1 : Tester la communication avec votre box (Passerelle)

Permet de vérifier si le câble ou le Wi-Fi fonctionne entre le PC et la box internet (remplacez par l'adresse de votre passerelle, souvent ``192.168.1.1``) :
```bash
ping -c 4 192.168.1.1
```
### Étape 2 : Tester l'accès à l'Internet global (sans DNS)

Permet de vérifier si les paquets sortent du domicile en interrogeant un serveur DNS public très fiable (ici, celui de Google ``8.8.8.8``) :
```bash
ping -c 4 8.8.8.8
```
_Si ce ping fonctionne mais que vous ne pouvez pas naviguer sur le web, votre connexion fonctionne, mais vos paramètres de serveurs DNS sont erronés._

### Étape 3 : Tester la résolution de noms (DNS)

Permet de vérifier si Linux arrive à traduire un nom de domaine en adresse IP :
```bash
ping -c 4 google.com
```

## 3. Alternative moderne et interactive : ``mtr``

Si vous cherchez un outil professionnel pour analyser les coupures réseau ou les pertes de paquets en temps réel sur le chemin entre votre PC et un serveur, l'outil ****mtr**** (My Traceroute) est le graal. Il combine ``ping`` et ``traceroute``.

### Installation et utilisation : 
1. Installer l'outil : 
```bash
sudo apt install mtr-tiny
```
2. Lancer le suivi vers un site (par exemple google.com) :
```bash
mtr google.com
```
Une interface dynamique va s'ouvrir dans le terminal, listant tous les routeurs internet par lesquels passent vos données, avec le taux de perte de paquets pour chacun d'eux. Pour quitter, appuyez sur la touche ``q``.
