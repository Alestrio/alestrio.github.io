---
author: "Alexis LEBEL"
title: "[WIP] LSC 1080P : autopsie d’une caméra cloud Tuya trop bavarde"
date: 2026-06-25
lastmod: 2026-12-17
draft: false
toc: true
description: "Du cloud au local : rétro-ingénierie d’un firmware Linux embarqué pour reprendre le contrôle d’une caméra IP."
tags: ["hardware-hacking", "reverse-engineering", "tuya", "lsc-1080p", "camera-ip", "firmware", "u-boot", "spi-flash", "linux-embarque", "rtsp", "watchdog", "iot-security", "cybersecurite", "homelab"]
thumbnail: /images/2026/06/uart.jpg
---

Cet article existe aussi en version courte (lien)

# Transparence - Utilisation de l'IA

L'intelligence artificielle a été utilisée pour aider lors de l'enquête et de la rédaction de cet article, dans les cas suivants :

- Recherche documentaire préliminaire
- Analyse des fonctions désassemblées
- Mise en forme du plan détaillé de l'article à partir de notes de brouillon et de snippets de code
- Rephrasage, correction orthographique et grammaticale
- Traduction intégrale en Anglais

# Introduction

Une caméra IP à une vingtaine d’euros, un flux vidéo accessible depuis Home Assistant… et des connexions permanentes vers Internet. C’est le point de départ de cette investigation sur une caméra **LSC Smart Connect 1080P**, vendue chez Action et intégrée à l’écosystème Tuya.

Mon objectif est simple : **rendre locale une caméra pensée pour le cloud**. Le flux RTSP existe déjà ; il s’agit de le conserver tout en supprimant, autant que possible, les dépendances à l’infrastructure distante.

L’exercice est moins trivial qu’il n’y paraît. Une grande partie des fonctionnalités est regroupée dans un seul processus, `dgiot`. Le système racine est en lecture seule et un watchdog matériel impose de maintenir l’application en fonctionnement.

Nous allons donc partir de l’observation réseau, tester quelques modifications réversibles, puis remonter progressivement jusqu’au firmware ARM et au bootloader U-Boot. L’idée n’est pas de proposer une méthode universelle pour les caméras Tuya, mais de documenter une investigation : les hypothèses, les fausses pistes et les résultats obtenus, sans flasher avant d’avoir validé les modifications en fonctionnement.

# Base de départ : accès root et RTSP local

Cette caméra a déjà fait l’objet de plusieurs travaux de reverse engineering. Autant s’appuyer dessus plutôt que de repartir de zéro.

Les caractéristiques documentées de la plateforme sont les suivantes :

| Composant | Caractéristique |
|---|---|
| Modèle | LSC Smart Connect 1080P |
| SoC | Fullhan FH8626V100 |
| Architecture | ARMv7, 32 bits, little-endian |
| Noyau | Linux 4.9.129 |
| Firmware | Branche 7.6.x |

Trois ressources servent de point de départ :

- L’article d’Alexander Bilz, pour l’identification du matériel, l’accès système et les services exposés.
- Le dépôt `guino/LSC1080P`, pour l’activation de Telnet via `product.cof`.
- Le dépôt `berobloom/LSCIndoorCameraLocal1080p`, que nous retrouverons plus loin pour l’accès à U-Boot.

## Obtenir un shell root

Il suffit de placer un fichier `product.cof` sur la carte SD :

```ini
[DEFAULT_SETTING]
telnet=1
```

Après insertion de la carte et redémarrage, la caméra lance un serveur Telnet. Sur mon réseau, la connexion se fait ainsi :

```sh
telnet 192.168.1.12
```

Les identifiants documentés pour ce firmware sont :

```text
login: root
password: dgiot010
```

Nous disposons alors d’un shell root pour inspecter les processus, les connexions réseau et les partitions de la caméra.

Attention : Telnet ne chiffre pas les échanges et ces identifiants sont connus publiquement. Je réserve donc cet accès au réseau local d’investigation, sans l’exposer à Internet.

## Récupérer le flux vidéo

La caméra expose deux flux RTSP sur le port `8554` :

```text
rtsp://192.168.1.12:8554/main
rtsp://192.168.1.12:8554/sub
```

`main` correspond au flux principal, `sub` au flux secondaire, généralement moins gourmand en bande passante.

Il est donc déjà possible de consulter la vidéo sans passer par l’application mobile. C’est aussi notre principal critère de non-régression : après chaque modification, le RTSP doit rester fonctionnel.

# Observation réseau : à qui parle la caméra ?

## Une connexion distante et un processus central

Depuis le shell de la caméra, la commande suivante permet de lister les sockets réseau et leurs processus associés :

```sh
netstat -tupn
```

Une connexion attire mon attention :

```text
tcp  0  0  192.168.1.12:55804  3.124.225.12:8883  ESTABLISHED  124/dgiot
```

Le processus `dgiot` maintient une connexion TCP vers `3.124.225.12`, sur le port `8883`. Ce port est habituellement utilisé pour **MQTT over TLS**, notamment pour les remontées d’état et la réception de commandes des équipements IoT.

C’est un indice, pas une identification formelle du protocole. Rien ne permet encore de dire si cette connexion transporte de la vidéo.

Pourquoi ne pas simplement arrêter `dgiot` ? Parce que le binaire semble regrouper la gestion audio/vidéo, le serveur RTSP, les communications Tuya et l’alimentation du watchdog. Tuer le processus reviendrait à perdre les fonctionnalités que nous cherchons à conserver.

## Distinguer le RTSP local du trafic distant

Depuis mon FortiGate, je capture les échanges sur le port RTSP :

```sh
diagnose sniffer packet any 'host 192.168.1.12 and port 8554' 4 0 a
```

Lors de la consultation de la caméra depuis Home Assistant, j’observe notamment :

```text
192.168.1.12.8554  -> 10.128.0.20.52590
10.128.0.20.52590 -> 192.168.1.12.8554
```

L’adresse `10.128.0.20` correspond à la machine hébergeant Home Assistant dans mon Homelab. Il s’agit bien ici d’une session RTSP locale entre deux sous-réseaux, et non d’un envoi de données vers Internet.

| Communication | Destination | Port |
|---|---|---|
| RTSP local | Home Assistant | TCP 8554 |
| MQTT/TLS présumé | Infrastructure distante | TCP 8883 |

Le trafic à préserver et celui à investiguer commencent donc à se distinguer.

## Pourquoi ne pas simplement utiliser le pare-feu ?

En théorie, le FortiGate devrait permettre de contrôler les communications de la caméra. Pourtant, en consultant sa table de sessions :

```sh
diagnose sys session filter clear
diagnose sys session filter src 192.168.1.12
diagnose sys session list
diagnose sys session filter clear
```

J’obtiens :

```text
total session: 0
```

C’est surprenant : la caméra possède une route par défaut vers le FortiGate et affiche une connexion TCP établie. La cause exacte de cette absence de visibilité n’est pas identifiée à ce stade. Elle ne prouve ni l’absence de trafic ni un contournement du pare-feu.

Une première piste envisagée était de distinguer le plan de contrôle des éventuels flux vidéo distants en filtrant les communications sortantes :

| Destination | Protocole | Action envisagée |
|---|---|---|
| DNS local | TCP/UDP 53 | Autoriser |
| NTP local | UDP 123 | Autoriser |
| Service MQTT présumé | TCP 8883 | Autoriser temporairement |
| Internet | UDP | Bloquer |
| Autres destinations | Tous | Bloquer par défaut |

Les connexions RTSP initiées depuis Home Assistant seraient autorisées séparément. Ce filtrage reste une hypothèse de travail : un flux vidéo peut aussi transiter sur TCP ou passer par un relais.

L’architecture que je privilégierais pour isoler durablement ce type d’équipement serait plutôt la suivante :

```text
                     Internet
                         |
                        Box
                         |
                     FortiGate
                      /      \
              VLAN Homelab   VLAN IoT
                   |             |
            Home Assistant    SSID IoT
                                 |
                            Caméra LSC
```

Avec le FortiGate comme unique passerelle, on pourrait interdire l’accès à Internet par défaut et n’autoriser que les échanges locaux nécessaires.

Je ne dispose toutefois pas encore de la borne Wi-Fi dédiée nécessaire à cette configuration. Et surtout, même isolée, la caméra continuerait potentiellement à tenter de joindre son cloud.

Puisque nous avons un accès root, essayons plutôt d’agir directement sur la caméra.

# Premier contournement : blackhole réseau

## Détourner une route IP

Pour rendre inaccessible le serveur distant identifié précédemment, j’ajoute une route spécifique vers `3.124.225.12`, en utilisant comme passerelle une adresse du réseau local qui ne route pas le trafic :

```sh
route add -host 3.124.225.12 gw 192.168.1.31
route -n
```

L’entrée attendue est la suivante :

```text
Destination     Gateway         Genmask          Flags Iface
3.124.225.12    192.168.1.31    255.255.255.255  UGH   wlan0
```

Une route `/32` est plus spécifique que la route par défaut : elle est donc prioritaire pour cette destination (*Longest Prefix Match*). Si le prochain saut `192.168.1.31` ne répond pas aux requêtes ARP, les paquets ne peuvent pas être transmis.

Ce n’est pas une véritable route de type `blackhole` au sens Linux, mais un détournement vers un prochain saut inaccessible. Le trafic destiné aux autres adresses, notamment le RTSP local, n’est pas directement affecté.

La modification est facilement réversible :

```sh
route del -host 3.124.225.12
```

Aucun changement du firmware n’est nécessaire.

## Automatiser le blocage

La route disparaît au redémarrage. En revanche, le répertoire `/etc/conf` est monté en lecture/écriture et son contenu est persistant.

J’y place donc un script qui attend jusqu’à 60 secondes l’initialisation du Wi-Fi, remplace la route et journalise son exécution :

```sh
cat > /etc/conf/block_tuya_cloud.sh <<'EOF'
#!/bin/sh

CLOUD_IP="3.124.225.12"
BLACKHOLE_GW="192.168.1.31"

# Attendre que wlan0 ait une IP
i=0
while [ $i -lt 30 ]; do
    if ifconfig wlan0 2>/dev/null | grep -q "inet addr"; then
        break
    fi
    sleep 2
    i=$((i+1))
done

# Nettoyage puis ajout de la route
route del -host "$CLOUD_IP" 2>/dev/null
route add -host "$CLOUD_IP" gw "$BLACKHOLE_GW"

# Journalisation
echo "$(date) blackhole $CLOUD_IP via $BLACKHOLE_GW" \
    >> /tmp/block_tuya_cloud.log

route -n >> /tmp/block_tuya_cloud.log
EOF
```

Pour le tester :

```sh
chmod +x /etc/conf/block_tuya_cloud.sh
/etc/conf/block_tuya_cloud.sh

cat /tmp/block_tuya_cloud.log
route -n
```

Les logs sont placés dans `/tmp` afin d’éviter des écritures répétées en flash. La table de routage permet de vérifier si la modification a bien été appliquée ; elle ne suffit pas à démontrer l’absence de communications cloud.

## Un premier pas, mais pas une solution

Ce blocage présente trois limites :

- **Il cible une seule IP.** Un autre serveur ou une nouvelle résolution DNS suffit à rendre la route inefficace contre cette nouvelle destination.
- **Il ne modifie pas `dgiot`.** Le SDK peut continuer ses tentatives de connexion et de reconnexion.
- **Il n’est pas autonome.** Le script survit au redémarrage, mais ni la route ni les logs ne sont conservés.

Le dernier point nous amène à un problème typique du Linux embarqué : le système racine est un SquashFS en lecture seule. La zone JFFS2 montée sous `/etc/conf` est modifiable, mais les scripts d’initialisation ne le sont pas directement.

**Comment faire exécuter notre script automatiquement au démarrage sans modifier immédiatement le firmware ?**

C’est à partir de cette question que l’investigation va progressivement basculer du réseau vers le reverse engineering de `dgiot`.

# Les limites du système embarqué : premiers pas dans le reverse engineering

Nous disposons maintenant d’un script capable de bloquer une destination distante depuis la caméra. Reste à trouver un moyen de l’exécuter automatiquement au démarrage.

Sur un système Linux classique, cela ne poserait pas beaucoup de difficultés. Sur notre caméra, les choses sont un peu différentes.

## Un système de fichiers en lecture seule

Commençons par regarder l’organisation du stockage :

```sh
df -h
```

```text
/dev/root        5.1M  5.1M      0 100% /
/dev/mtdblock5  10.0M  7.6M   2.4M  76% /etc/conf
/dev/mmcblk0p1 236.3G 713.8M 235.6G   0% /mnt
```

Trois espaces de stockage nous intéressent :

| Point de montage | Rôle | Lecture/écriture |
|---|---|---|
| `/` | Système racine SquashFS | Lecture seule |
| `/etc/conf` | Configuration persistante JFFS2 | Oui |
| `/mnt` | Carte SD | Oui |

Le SquashFS est un système de fichiers compressé conçu pour être utilisé en lecture seule. Il est particulièrement adapté aux systèmes embarqués disposant de peu d’espace de stockage.

Le problème n’est donc pas réellement que la partition racine affiche un taux d’occupation de 100 %, mais qu’elle est structurellement non modifiable.

Même avec les droits root, nous ne pouvons pas simplement y ajouter un fichier.

## Comprendre la séquence de démarrage

Je commence par examiner le contenu de `/etc/init.d/rcS`, le script d’initialisation principal du système.

Celui-ci monte les systèmes de fichiers nécessaires, initialise plusieurs répertoires temporaires, puis exécute les scripts présents dans `/etc/init.d/` :

```sh
for initscript in /etc/init.d/S[0-9][0-9]*
do
    if [ -x $initscript ]; then
        echo "[RCS]: $initscript"
        $initscript
    fi
done
```

On retrouve notamment les fichiers suivants :

```text
/etc/init.d/S01udev
/etc/init.d/S02init_rootfs
/etc/init.d/S03network
/etc/init.d/rcS
```

Le script `S02init_rootfs` monte la partition de configuration persistante :

```sh
mount -t jffs2 /dev/mtdblock5 /etc/conf
```

Plus loin, `rcS` appelle `/usr/init/app_init.sh`, qui charge notamment les modules du noyau nécessaires au Wi-Fi, aux capteurs et au traitement vidéo, avant de démarrer les deux processus applicatifs :

```sh
cd /usr/bin
./daemon &
./dgiot &
```

La séquence de démarrage peut donc être résumée ainsi :

```text
Démarrage du noyau Linux
        |
        v
/etc/init.d/rcS
        |
        +-- S01udev
        |
        +-- S02init_rootfs
        |      └── Montage de /etc/conf
        |
        +-- S03network
        |
        └── /usr/init/app_init.sh
               |
               +-- Chargement des modules
               +-- daemon
               └── dgiot
```

À première vue, `rcS` ou `app_init.sh` constitueraient des emplacements idéaux pour appeler notre script de blocage réseau.

Une tentative de modification de `rcS` confirme cependant la limitation précédente :

```text
-sh: can't create /etc/init.d/rcS: Read-only file system
```

Impossible également d’ajouter un script `S99custom` dans `/etc/init.d/`.

Il va donc falloir trouver un mécanisme déjà présent dans le firmware permettant d’exécuter du code depuis une zone modifiable.

## À la recherche d’un point d’accroche

Le contenu de `/etc/conf` fournit quelques pistes :

```text
Config/
custom/
deviceinfo
deviceinfo-bk
product.cof
product.cof-bk
systemTime
tuya/
```

Un chemin attire particulièrement mon attention :

```text
/etc/conf/custom/CustomConfig2
```

Le nom est intéressant. S’agirait-il d’un mécanisme de personnalisation prévu par le constructeur ?

Pour savoir si `dgiot` utilise effectivement ce répertoire, je commence par rechercher les chaînes de caractères présentes dans son exécutable.

Sur une copie du binaire, la commande `strings` permet d’extraire les chaînes imprimables sans avoir besoin du code source :

```sh
strings -a -tx bins/dgiot.bin | grep -Ei \
'custom|product|/etc/conf|/mnt|/tmp|/bin/sh|\.sh|system|popen|exec|telnet|reboot'
```

L’option `-tx` permet également d’obtenir leur position dans le fichier, ce qui nous sera utile par la suite.

Parmi les résultats, on retrouve notamment :

```text
execvp
popen
execlp
exec_cmd
Exec Cmd:%s
/etc/conf/custom/CustomConfig2
/etc/conf/Config/Json
/mnt/product.cof
/etc/conf/product.cof
telnetd &
touch /tmp/no_voice_prompt_flag
```

`dgiot` référence bien notre répertoire `CustomConfig2`, mais sa seule présence dans le binaire ne suffit pas à démontrer qu’il permet d’exécuter des scripts. Il pourrait simplement contenir des paramètres de configuration du SDK Tuya.

En revanche, la présence de fonctions comme `execlp`, `popen` et `exec_cmd`, associée à des commandes shell écrites en dur, ouvre une autre piste.

Nous savons d’ailleurs déjà que `dgiot` est capable de déclencher une commande à partir d’un paramètre de configuration : c’est ainsi que nous avons activé Telnet.

## Que peut-on réellement faire avec product.cof ?

Pour rappel, nous avons obtenu notre accès root en plaçant le fichier suivant sur la carte SD :

```ini
[DEFAULT_SETTING]
telnet=1
```

L’analyse du binaire permet de retrouver le mécanisme d’importation de ce fichier, depuis `/mnt/product.cof` vers `/etc/conf/product.cof`, ainsi que la gestion de sa copie de sauvegarde.

Plusieurs autres paramètres apparaissent dans le binaire :

```text
DEFAULT_SETTING
telnet
forceBurnLicense
stationssid
STATION
stationpwd
aging_test
AGING_SETTING
```

La fonction `GetProductCof()` utilise notamment `read_profile_string()` pour lire les paramètres du fichier INI. Certaines valeurs sont ensuite converties avec `strtol()` et stockées dans une structure interne nommée `_PRODUCT_COF`.

En examinant le désassemblage de la fonction `main()`, on retrouve le test associé à l’activation de Telnet :

```asm
2339c: ldrb r3, [r6, #90]   ; ProductCof_g.telnet
233a0: cmp  r3, #1
233a4: beq  234e4
```

Ces trois instructions ARM correspondent au chargement de la valeur du paramètre, à sa comparaison avec `1`, puis à un branchement conditionnel.

En simplifiant le comportement observé, on obtient une logique équivalente à :

```c
if (ProductCof_g.telnet == 1) {
    execlp("sh", "sh", "-c", "telnetd &", NULL);
}
```

Malheureusement, la commande exécutée est inscrite directement dans le binaire. Je n’ai pas identifié de chemin permettant de transmettre librement une commande shell depuis `product.cof`.

Le fichier constitue donc un point d’entrée pour la configuration de l’application, mais pas, d’après cette analyse, un mécanisme d’exécution arbitraire de commandes.

Cependant, si la commande est écrite en dur dans le binaire, pourquoi ne pas modifier directement la chaîne de caractères correspondante ?

## Modifier un binaire sans son code source

Une première possibilité serait de remplacer la chaîne `telnetd &` par une autre commande.

Je préfère écarter cette idée : Telnet constitue actuellement mon seul accès root pratique à la caméra. Autant éviter de supprimer moi-même mon accès de maintenance.

En poursuivant la recherche, je retrouve plusieurs commandes liées aux annonces vocales de la caméra :

```sh
strings -a -tx bins/dgiot.bin | grep -E 'voice_prompt|no_voice'
```

```text
39cb2c touch /etc/conf/voice_prompt_flag
3a6c00 /etc/conf/voice_prompt_flag
3a6c50 touch /tmp/no_voice_prompt_flag
3a6c70 rm -rf /etc/conf/voice_prompt_flag
```

La commande située à l’offset `0x3a6c50` semble être liée à la gestion des annonces vocales après redémarrage. Elle paraît moins critique que le lancement du serveur Telnet.

L’idée est alors de détourner cette commande pour appeler un script intermédiaire situé dans `/etc/conf`.

Il s’agit ici de modifier uniquement les données contenues dans l’exécutable, sans toucher aux instructions ARM. En conservant la taille et la disposition du fichier, nous évitons de déplacer les différentes sections du binaire.

Cette technique, relativement rudimentaire, pourrait également être utilisée pour modifier les destinations réseau inscrites en dur dans `dgiot`.

Je décide donc d’explorer deux pistes en parallèle :

- Modifier une commande shell existante pour appeler notre script de routage.
- Remplacer directement certaines destinations cloud présentes dans le binaire.

## Premier patch réseau : remplacer les destinations Tuya

L’analyse des chaînes de caractères révèle plusieurs domaines associés aux services distants :

| Chaîne identifiée | Rôle supposé |
|---|---|
| `h2-we.iot-dns.com` | Résolution et découverte |
| `h2.iot-dns.com` | Résolution et découverte |
| `https://a2.tuyaeu.com/d.json` | Configuration régionale |
| `https://a2-weaz.tuyaeu.com/d.json` | Configuration régionale |
| `m2.tuyaeu.com` | MQTT |
| `m2-weaz.tuyaeu.com` | MQTT |

Pourquoi ne pas remplacer ces destinations par l’adresse de loopback `127.0.0.1` ?

Pour éviter de modifier la structure du fichier ELF, les chaînes de remplacement doivent être de taille inférieure ou égale aux chaînes originales. Les octets restants sont complétés par des octets nuls (`0x00`).

Par exemple :

```text
Avant : m2.tuyaeu.com
Après : 127.0.0.1\0\0\0\0
```

Un script Python permet d’automatiser ces substitutions sur une copie de l’exécutable, nommée `dgiot_nocloud.bin`.

Les modifications obtenues sont les suivantes :

```text
0x3cab00  h2-we.iot-dns.com
0x3cab14  h2.iot-dns.com
0x3cbc78  https://a2.tuyaeu.com/d.json
0x3cbcbc  https://a2-weaz.tuyaeu.com/d.json
0x3e1634  m2.tuyaeu.com
0x3e1644  m2-weaz.tuyaeu.com
```

Une vérification avec `strings` permet de contrôler les substitutions avant de transférer le binaire modifié sur la carte SD.

Le premier essai consiste à arrêter l’application originale, puis à lancer sa version modifiée :

```sh
killall dgiot && /mnt/dgiot_nocloud.bin
```

Le programme démarre, mais des erreurs apparaissent rapidement :

```text
open watchdog dev fail
err(wdt_keep_alive,22): Bad file descriptor
```

La caméra finit par redémarrer.

Plus intéressant encore, pendant les essais, certaines connexions distantes restent visibles malgré les modifications :

```text
tcp 0 0 192.168.1.12:39072 3.124.225.12:8883 ESTABLISHED 2072/dgiot_nocloud.
tcp 0 0 192.168.1.12:45529 63.177.1.197:1443 ESTABLISHED 2072/dgiot_nocloud.
tcp 0 0 192.168.1.12:8554 192.168.1.11:64829 ESTABLISHED 2072/dgiot_nocloud.
```

Le flux RTSP local apparaît toujours, mais les communications distantes également.

Deux problèmes distincts se présentent donc :

- Le remplacement des domaines visibles ne suffit pas à supprimer toutes les connexions cloud. Le SDK dispose vraisemblablement d’autres mécanismes de découverte, de cache ou de résolution.
- Le remplacement à chaud de `dgiot` perturbe le fonctionnement du watchdog, pour une raison qui reste encore à déterminer.

Ces premiers essais montrent les limites d’une modification basée uniquement sur les chaînes de caractères. Ils montrent surtout qu’il serait prématuré de réintégrer notre binaire modifié dans le firmware.

Il va désormais falloir comprendre plus précisément ce que contient `dgiot`, comment ses différents composants communiquent et, surtout, comment isoler les fonctionnalités cloud du reste de l’application.

Pour cela, nous allons quitter temporairement le shell de la caméra et travailler directement sur une copie de son firmware.

# Du firmware au premier patch fonctionnel

Les premiers essais ont montré qu’il était possible de modifier le comportement de `dgiot` en intervenant directement sur les chaînes de caractères de son exécutable. Mais entre les connexions cloud toujours présentes et les redémarrages intempestifs, cette approche atteint rapidement ses limites.

Avant d’aller plus loin, il devient nécessaire de mettre en place un environnement d’analyse plus propre, dans lequel nous pourrons travailler sur des copies du firmware et tester nos modifications sans risquer de rendre la caméra inutilisable.

## Sauvegarder le firmware

Avant toute manipulation potentiellement irréversible, je commence par sauvegarder le contenu de la mémoire flash de la caméra.

Sous Linux, les mémoires flash des systèmes embarqués sont généralement exposées à travers le sous-système **MTD** (*Memory Technology Device*).

La commande suivante permet de consulter le partitionnement reconnu par le noyau :

```sh
cat /proc/mtd
ls -l /dev/mtd*
```

Les différentes partitions contiennent notamment le bootstrap, le bootloader U-Boot, son environnement, le noyau Linux, le système de fichiers racine et la configuration persistante de la caméra.

L’accès root obtenu précédemment permet de lire directement ces partitions depuis le système en fonctionnement. Je sauvegarde donc leur contenu brut sur la carte SD :

```sh
mkdir -p /mnt/dump

for m in /dev/mtd[0-9]*; do
    name=$(basename "$m")
    cat "$m" > "/mnt/dump/$name.bin"
done
```

Je génère également un fichier d’empreintes et une archive de la configuration :

```sh
md5sum /mnt/dump/*.bin > /mnt/dump/md5sums.txt
tar czf /mnt/dump/etc_conf.tar.gz /etc/conf
```

Nous disposons ainsi d’une copie des partitions pour travailler hors caméra et d’une référence à laquelle comparer les futures images modifiées.

Cette sauvegarde sera également utile si une modification du firmware tourne mal. Elle ne constitue toutefois pas, à elle seule, une garantie de récupération : encore faut-il disposer d’un moyen de réécrire la flash. Nous reviendrons sur ce point lors de l’analyse du bootloader.

## Extraire le système de fichiers

La partition `mtd4` contient le système de fichiers racine SquashFS que nous avons rencontré précédemment.

Pour en extraire le contenu, j’utilise **Binwalk**, un outil d’analyse de firmwares capable d’identifier et d’extraire différents formats de données au sein d’une image binaire.

```sh
binwalk -e mtd4_rootfs.bin
```

On récupère ainsi une copie de l’arborescence Linux de la caméra :

```text
squashfs-root/
├── bin/
├── etc/
│   └── init.d/
│       └── rcS
├── lib/
│   ├── libIOTCAPIs.so
│   ├── libAVAPIs.so
│   └── libsCHL.so
└── usr/
    ├── bin/
    │   ├── daemon
    │   └── dgiot
    └── init/
        └── app_init.sh
```

Nous retrouvons les scripts d’initialisation étudiés précédemment, les deux exécutables applicatifs, ainsi que plusieurs bibliothèques partagées.

L’utilisation de la commande `file` sur ces différents binaires révèle une information particulièrement intéressante :

| Binaire | Type | Symboles |
|---|---|---|
| `dgiot` | Exécutable ELF ARM | Non stripped |
| `daemon` | Exécutable ELF ARM | Stripped |
| `libIOTCAPIs.so` | Bibliothèque partagée | Stripped |
| `libAVAPIs.so` | Bibliothèque partagée | Stripped |
| `libsCHL.so` | Bibliothèque partagée | Stripped |

Contrairement aux autres composants, `dgiot` conserve sa table de symboles.

Lors de la compilation d’un programme, les noms de nombreuses fonctions et variables peuvent être conservés dans le fichier ELF. Ces informations sont souvent supprimées lors de la production d’un firmware afin de réduire sa taille.

Ici, elles sont toujours présentes. Nous n’avons pas le code source, mais nous disposons d’une partie du vocabulaire utilisé par les développeurs pour structurer leur application.

Cela va considérablement faciliter la suite de l’analyse.

## Ouvrir la boîte noire dgiot

Je commence par examiner la structure de l’exécutable avec quelques outils classiques :

```sh
readelf -h usr/bin/dgiot
readelf -d usr/bin/dgiot
readelf -Ws usr/bin/dgiot
```

Ces commandes permettent respectivement de consulter l’en-tête ELF, les informations de liaison dynamique et les tables de symboles.

Parmi les dépendances dynamiques, on retrouve notamment :

```text
libAVAPIs.so
libIOTCAPIs.so
libsCHL.so
libpthread.so.0
libdl.so.0
libstdc++.so.6
libc.so.0
```

Les deux premières bibliothèques correspondent à la pile TUTK/IOTC, utilisée notamment pour établir des communications P2P entre des équipements connectés et leurs clients distants.

Plusieurs fonctions associées apparaissent dans les symboles importés par `dgiot` :

```text
IOTC_Initialize2
IOTC_Device_Login
IOTC_Listen
IOTC_Session_Check
IOTC_Session_Close
IOTC_Set_Max_Session_Number
```

La recherche de chaînes de caractères dans l’exécutable fait également apparaître des noms de fichiers sources :

```text
Tuya.cpp
tuya_main.cpp
tuya_ipc_p2p.cpp
tuya_ipc_mqt_proccess.c
mqtt_client.c
direct_conect_tuya.c
tuya_tls.c
tuya_tcp.c
tuya_udp.c
tuya_nat_detector.c
tuya_stun_message.c
tuya_relay_session.c
live_rtsp.cpp
VideoRTSPMan.cpp
Wdt.c
```

Ces noms donnent une première idée de l’organisation interne de l’application.

On commence notamment à distinguer plusieurs ensembles fonctionnels :

```text
dgiot
 │
 ├── Acquisition et traitement audio/vidéo
 ├── Serveur RTSP local
 ├── SDK Tuya
 │    ├── MQTT
 │    ├── Communications P2P
 │    ├── STUN / NAT traversal
 │    └── Relais réseau
 ├── Bibliothèques TUTK / IOTC
 └── Gestion du watchdog
```

Il ne s’agit pas encore d’un véritable graphe d’appels, mais d’une première cartographie basée sur les chaînes, les symboles et les dépendances du binaire. La présence d’une fonctionnalité dans le firmware ne prouve pas nécessairement qu’elle est utilisée sur notre modèle de caméra.

Cette organisation laisse néanmoins entrevoir une possibilité intéressante : si le RTSP et les communications cloud sont suffisamment indépendants au sein de `dgiot`, nous pourrions intervenir sur leur initialisation respective plutôt que de bloquer aveuglément les communications réseau.

Pour la suite, je travaille principalement avec les outils suivants :

| Outil | Utilisation |
|---|---|
| `strings` | Recherche de chaînes et d’offsets |
| `readelf` | Analyse de la structure ELF |
| `nm` | Extraction des symboles |
| `c++filt` | Démanglage des noms de fonctions C++ |
| `objdump` | Désassemblage ARM |
| `xxd` | Inspection hexadécimale |
| Python | Automatisation des modifications binaires |

Ghidra n’étant pas disponible dans mon environnement d’analyse, je vais essentiellement travailler en ligne de commande. La présence des symboles rend cette approche tout à fait envisageable.

## Valider le premier patch applicatif

Avant de commencer à modifier des instructions ARM, je souhaite valider une hypothèse plus simple : peut-on modifier une commande shell existante dans `dgiot` pour lui faire exécuter notre script de blocage réseau ?

Pour rappel, nous avions identifié cette commande à l’offset fichier `0x3a6c50` :

```sh
touch /tmp/no_voice_prompt_flag
```

Sur une copie du binaire, je remplace cette chaîne par :

```sh
/etc/conf/x &
```

Le script `/etc/conf/x` sert simplement de point d’entrée vers le mécanisme de blocage développé précédemment, avec une trace permettant de vérifier son exécution :

```sh
#!/bin/sh

/etc/conf/block_tuya_cloud.sh
echo "$(date) /etc/conf/x executed" >> /tmp/etc_conf_x.log
```

La commande originale de lancement de Telnet reste volontairement intacte.

Pour transférer rapidement les différentes versions du binaire vers la caméra, j’utilise un serveur TFTP temporaire sur ma machine d’analyse, avec [Tftpd64](https://github.com/PJO2/tftpd64/releases/).

Depuis la caméra :

```sh
tftp -g -r dgiot_patched.bin \
    -l /dev/dgiot_patched.bin 192.168.1.11

chmod +x /dev/dgiot_patched.bin
```

Cela permet de tester un exécutable depuis une zone temporaire, sans modifier le système racine.

La commande détournée n’est cependant pas exécutée systématiquement. Elle appartient à une branche conditionnelle liée à la gestion des annonces vocales après redémarrage.

Après avoir ajusté l’état des fichiers associés à cette fonctionnalité et relancé le binaire, je retrouve finalement la trace attendue :

```text
Mon Jun 22 23:20:41 UTC 2026 /etc/conf/x executed
```

La table de routage contient également notre entrée :

```text
3.124.225.12  192.168.1.31  255.255.255.255  UGH  wlan0
```

Nous avons donc réussi à modifier le comportement de l’application sans disposer de son code source.

Cela reste une preuve de concept : après redémarrage, la caméra utilise toujours le binaire original présent dans le SquashFS.

Mais un autre problème vient perturber les essais.

## Le piège du watchdog

Depuis les premiers tests, le remplacement à chaud de `dgiot` provoque régulièrement un redémarrage de la caméra.

Les logs du binaire modifié affichent notamment :

```text
open watchdog dev fail
err(wdt_keep_alive,22): Bad file descriptor
```

Un watchdog matériel est un mécanisme de surveillance destiné à redémarrer un système lorsqu’il ne répond plus correctement.

Son fonctionnement repose sur un compteur que le logiciel doit réinitialiser périodiquement. Si l’application se bloque et cesse de réinitialiser ce compteur, le watchdog finit par déclencher un redémarrage.

```text
Fonctionnement normal

Application ── heartbeat ──► Watchdog
    │                            │
    └── Continue de fonctionner  └── Compteur réinitialisé


Application bloquée

Application ────── X ──────► Watchdog
                                 │
                                 └── Expiration → RESET
```

Sur notre caméra, ce mécanisme est exposé à travers `/dev/watchdog`.

```sh
ls -l /dev/watchdog
dmesg | grep -Ei 'watchdog|wdt'
```

```text
crw-------  1 root root  10, 130  /dev/watchdog

[6.748227] fh_wdt: [wdt] set topval: 5
[6.748398] fh_wdt: [wdt] set topval: 8
```

À première vue, le problème pourrait simplement venir du délai entre l’arrêt de `dgiot` et le démarrage de son remplaçant.

Pourtant, une tentative d’ouverture du périphérique retourne :

```text
can't create /dev/watchdog: Device or resource busy
```

Pourquoi le périphérique reste-t-il occupé alors que l’application originale a été arrêtée ?

Pour comprendre, j’inspecte les descripteurs de fichiers ouverts par les différents processus, à travers `/proc/<PID>/fd`.

Le résultat est assez inattendu :

```text
PID=124 COMM=dgiot
    FD=/proc/124/fd/3 -> /dev/watchdog

PID=136 COMM=telnetd
    FD=/proc/136/fd/3 -> /dev/watchdog
```

Le serveur Telnet possède lui aussi un descripteur ouvert vers le watchdog !

Nous avons probablement affaire à un problème classique d’héritage des descripteurs de fichiers sous Linux.

Lorsqu’un processus crée un processus enfant avec `fork()`, celui-ci hérite de ses descripteurs ouverts. Lors d’un appel à `exec()`, ces descripteurs restent également ouverts, sauf si leur attribut `FD_CLOEXEC` a été positionné.

Dans notre cas, `dgiot` semble ouvrir le watchdog avant de lancer `telnetd`, sans empêcher la transmission de son descripteur.

Le comportement observé devient alors beaucoup plus compréhensible :

```text
dgiot
 │
 ├── FD 3 : /dev/watchdog
 │
 └── lancement de telnetd
          │
          └── FD 3 : /dev/watchdog (hérité)
```

Lorsque je tue `dgiot` depuis ma session Telnet, le serveur Telnet reste vivant et conserve ce descripteur.

Le nouveau `dgiot` ne peut donc pas ouvrir correctement le périphérique. Son thread chargé d’alimenter le watchdog échoue, le compteur expire et la caméra redémarre.

Le problème n’est donc pas nécessairement lié à la modification du binaire, mais à la manière dont je remplace l’application en cours d’exécution.

## Stabiliser les essais en runtime

Il faut désormais remplacer `dgiot` sans laisser de processus conserver le descripteur du watchdog.

Je prépare pour cela un script de remplacement exécuté en arrière-plan, indépendant de la session Telnet.

Son rôle est de fermer les descripteurs hérités, d’arrêter les anciens processus `dgiot` et `telnetd`, de lancer le binaire modifié, puis de rétablir l’accès Telnet.

La connexion se coupe temporairement pendant l’opération, ce qui est normal puisque le serveur Telnet lui-même est arrêté.

Après reconnexion, je retrouve les processus suivants :

```text
2072 root  258m S  /mnt/dgiot_nocloud.bin
2083 root 1512  S  telnetd
```

Les threads internes de l’application sont également présents :

```text
Main
FeedDog
TimerManager
AudioManager
Pooled
AudioPrompt
```

Le thread `FeedDog`, chargé de maintenir le watchdog, fait toujours partie de l’application.

La caméra récupère son adresse IP en DHCP, initialise ses services audio et vidéo, et les deux flux RTSP restent accessibles :

```text
rtsp://192.168.1.12:8554/main
rtsp://192.168.1.12:8554/sub
```

Nous disposons enfin d’une méthode permettant de tester des versions modifiées de `dgiot` sur le matériel réel, sans devoir reconstruire et flasher le firmware à chaque essai.

Cela change assez radicalement la manière dont nous pouvons mener l’investigation.

Jusqu’ici, les modifications reposaient essentiellement sur des chaînes de caractères et des hypothèses concernant leur utilisation. Nous allons maintenant pouvoir intervenir directement sur les fonctions du programme, observer les conséquences de chaque modification et revenir au binaire original par un simple redémarrage.

Il reste toutefois à résoudre le problème initial : les communications cloud de la caméra.

Plutôt que de continuer à remplacer des noms de domaine, nous allons chercher à identifier précisément les fonctions responsables de l’initialisation des services distants, et déterminer lesquelles peuvent être neutralisées sans perturber le RTSP ni le watchdog.

# 8. Cartographie applicative : RTSP, TUTK et chemin Tuya réel

## 8.1 Objectif

Le patch de chaînes DNS a montré ses limites : le SDK Tuya possède ses propres mécanismes de cache, de résolution dynamique et de reconnexion. La suite de l’analyse consiste donc à rechercher des frontières fonctionnelles de plus haut niveau :

- initialisation du P2P TUTK/IOTC ;
- initialisation du SDK Tuya ;
- MQTT et découverte cloud ;
- P2P/WebRTC Tuya ;
- stockage cloud ;
- RTSP local, qui doit rester intact ;
- watchdog, qui doit continuer à être alimenté.

Avant de modifier le code ARM, il faut établir la disposition mémoire du binaire et reconstruire sa chaîne d’initialisation.

## 8.2 Préparation des chemins d’analyse

Les commandes suivantes sont exécutées depuis la racine du projet :

```sh
BIN="dump/_mtd4_rootfs.bin.extracted/squashfs-root/usr/bin/dgiot"
OUT="dump/analysis"
mkdir -p "$OUT/functions"
```

BIN désigne le binaire extrait du SquashFS. OUT regroupe les résultats afin de conserver une analyse reproductible.

## 8.3 Identification et empreinte du binaire

```sh
file "$BIN"
sha256sum "$BIN" > "$OUT/dgiot.sha256.txt"
readelf -hW "$BIN" > "$OUT/dgiot.elf-header.txt"
readelf -SW "$BIN" > "$OUT/dgiot.sections.txt"
readelf -lW "$BIN" > "$OUT/dgiot.segments.txt"
```

Résultats importants :

- ELF 32 bits little-endian pour ARM EABI5 ;
- exécutable dynamiquement lié ;
- interpréteur /lib/ld-uClibc.so.0 ;
- symboles non supprimés ;
- exécutable de type EXEC, donc non-PIE ;
- point d’entrée ELF : 0x00023ADC ;
- fonction main : 0x00022CDC.

Le caractère non-PIE est particulièrement utile : les adresses observées dans la table des symboles correspondent directement à celles du désassemblage.

## 8.4 Extraction et démangling des symboles

```sh
nm -n "$BIN" > "$OUT/dgiot.nm.txt"
nm -n -C "$BIN" > "$OUT/dgiot.nm.demangled.txt"
```

L’option -n trie les symboles par adresse. L’option -C transforme les noms C++ encodés, par exemple _Z7initP2pv, en noms lisibles comme initP2p().

Un premier index des fonctions d’initialisation a ensuite été produit :

```sh
grep -Ei \\
'(^| )(main|initP2p|initp2pServer|rtspThread|CTuya|tuya.*init|ipc.*init|mqtt|cloud.storage|direct.connect|watchdog|wdt)' \\
"$OUT/dgiot.nm.demangled.txt" \\
> "$OUT/dgiot.init-candidates.txt"
```

Quelques symboles structurants :

```sh
00022cdc T main
00035084 T CTuya::ThreadProc()
00035f70 T CTuya::init()
00035f78 T CTuya::start()
00044b98 T IPC_APP_Init_SDK(WIFI_INIT_MODE_E, char*)
0006b7b0 T initP2p()
0006b8ec T initp2pServer()
00079414 t rtspThread(void*)
000c80b4 T WatchdogCreate
0012d2dc T tuya_ipc_init_sdk
00135468 T tuya_ipc_cloud_storage_init
0015a300 T tuya_ipc_webrtc_init
00169e2c T tuya_p2p_rtc_init
00193f64 T direct_connect_tuya_cloud
001c9a10 T mqtt_client_start
```

## 8.5 Désassemblage ARM

```sh
arm-linux-gnueabi-objdump -d -C "$BIN" > "$OUT/dgiot.disasm"
arm-linux-gnueabi-objdump -dr -C "$BIN" > "$OUT/dgiot.disasm.relocs"
readelf -rW "$BIN" > "$OUT/dgiot.relocations.txt"
arm-linux-gnueabi-objdump -R "$BIN" > "$OUT/dgiot.dynamic-relocations.txt"
```

Les relocations et la PLT permettent de reconnaître les appels vers les bibliothèques dynamiques, notamment libIOTCAPIs.so et libAVAPIs.so.

## 8.6 Extraction des fonctions P2P et RTSP

Les fonctions ont été isolées dans des fichiers plus courts :

```sh
arm-linux-gnueabi-objdump -d \\
  --disassemble=_Z7initP2pv \\
  "$BIN" \\
  > "$OUT/functions/initP2p.asm"
```

```sh
arm-linux-gnueabi-objdump -d \\
  --disassemble=_Z13initp2pServerv \\
  "$BIN" \\
  > "$OUT/functions/initp2pServer.asm"
```

```sh
arm-linux-gnueabi-objdump -d \\
  --disassemble=_ZL10rtspThreadPv \\
  "$BIN" \\
  > "$OUT/functions/rtspThread.asm"
```

Pour retrouver leurs appelants :

```sh
grep -n -B 12 -A 16 \\
  -E 'blx?[[:space:]].*<(initP2p|initp2pServer|rtspThread)' \\
  "$OUT/dgiot.disasm" \\
  > "$OUT/dgiot.init-callsites.txt"
```

## 8.7 Chaîne P2P TUTK/IOTC reconstruite

Le désassemblage établit la chaîne suivante :

CTutk::ThreadProc()
  └── initp2pServer()
        ├── initConfig()
        └── initP2p()
              ├── InitAVInfo()
              ├── IOTC_Set_Device_Name()
              ├── IOTC_Set_Max_Session_Number(4)
              ├── IOTC_Initialize2()
              ├── IOTC_Get_Version()
              ├── IOTC_Get_Login_Info_ByCallBackFn()
              └── avInitialize(12)

initP2p() retourne 1 en cas de succès et 0 en cas d’échec. initp2pServer() retourne -1 si initConfig() échoue ; sinon, il effectue un tail-call vers initP2p().

La recherche de tous les appels IOTC a été réalisée avec :

```sh
grep -n -B 8 -A 12 \\
  -E 'blx?[[:space:]].*<(IOTC_|avInitialize|avDeInitialize)' \\
  "$OUT/dgiot.disasm" \\
  > "$OUT/dgiot.iotc-callsites.txt"
```

Elle révèle également :

- thread_Login() appelle IOTC_Device_Login() et recommence après 30 secondes en cas d’échec ;
- CTutk::ThreadProc() entre dans une boucle IOTC_Listen() ;
- jusqu’à quatre sessions semblent être gérées ;
- thread_ForAVServerStart() utilise IOTC_Session_Check(), IOTC_Session_Channel_ON/OFF() et les fonctions AV ;
- les sessions P2P consomment les flux audio/vidéo produits localement.

Une conséquence importante apparaît : neutraliser uniquement initP2p() sans interrompre le reste de CTutk::ThreadProc() serait risqué. La fonction appelante poursuit immédiatement la création de threads et la boucle IOTC_Listen() sans tester clairement le résultat de initp2pServer().

La frontière de patch la plus prometteuse est donc probablement le lancement de CTutk::ThreadProc() lui-même, ou son appelant, plutôt qu’un faux succès retourné par initP2p().

## 8.8 RTSP local séparé de la pile IOTC

Le chemin RTSP observé est :

rtspThread()
  └── VideoRTSPMan::Start()

rtsp_video_create()
  ├── VideoRTSPMan::createNew()
  └── VideoRTSPMan::Start()

Le RTSP exploite les flux capturés et leurs buffers, mais ne dépend pas directement de IOTC_Initialize2() ou de IOTC_Listen(). Cela renforce l’hypothèse qu’il est possible de supprimer la pile TUTK tout en conservant /main et /sub.

## 8.9 Deux piles P2P distinctes

L’analyse des symboles montre qu’il ne faut pas confondre :

1. la pile historique TUTK/IOTC, liée à libIOTCAPIs.so et libAVAPIs.so ;
2. la pile Tuya P2P/WebRTC intégrée dans dgiot, avec tuya_p2p_rtc_init, STUN, relay et signaling MQTT.

Neutraliser TUTK ne suffira donc pas nécessairement à supprimer toutes les communications P2P.

## 8.10 Organisation mémoire de la caméra

Les informations runtime ont été collectées dans :

```sh
cat dump/sysinfo/proc_mtd.txt
cat dump/sysinfo/proc_meminfo.txt
cat dump/sysinfo/proc_cmdline.txt
cat dump/sysinfo/mount.txt
cat dump/sysinfo/df_h.txt
```

La flash SPI de 8 MiB est découpée ainsi :

| Partition | Offset flash | Taille | Rôle |
| :---- | :---- | :---- | :---- |
| mtd0 | 0x000000 | 256 KiB | bootstrap |
| mtd1 | 0x040000 | 64 KiB | environnement U-Boot |
| mtd2 | 0x050000 | 256 KiB | U-Boot |
| mtd3 | 0x090000 | 1856 KiB | kernel uImage |
| mtd4 | 0x260000 | 5440 KiB | rootfs SquashFS |
| mtd5 | 0x7B0000 | 320 KiB | configuration JFFS2 |

Le noyau reçoit mem=36M, tandis que /proc/meminfo expose environ 31 MiB utilisables et aucun swap.

Le détail des segments virtuels de dgiot est notamment :

| Zone ELF | Adresse virtuelle | Propriété |
| :---- | :---- | :---- |
| segment principal | 0x00010000 | lecture/exécution |
| .text | 0x0001A640 | code ARM |
| .rodata | 0x003AA260 | chaînes et constantes |
| segment mutable | 0x00552630 | lecture/écriture |
| .data | 0x00554DC0 | variables initialisées |
| .bss | 0x005A3580 | variables globales initialisées à zéro |

Quelques objets globaux utiles ont également une adresse stable :

wdt_fd                    0x00599010
CTuya::instance::_instance 0x005A38B8
cloud_storage_ctl         0x00659E94

## 8.11 État de l’enquête

À cette étape :

- le RTSP paraît architecturalement distinct du P2P TUTK ;
- initP2p() est bien l’initialisation directe des bibliothèques IOTC/AV ;
- patcher seulement son retour est probablement insuffisant ou dangereux ;
- CTutk::ThreadProc() continue sans contrôler ce retour ;
- la pile P2P/WebRTC Tuya devra être traitée séparément ;
- les primitives réseau globales comme connect, send, recv, DNS ou TLS restent de mauvaises premières cibles ;
- le watchdog est indépendant des sous-systèmes cloud, mais impose de conserver le thread d’alimentation et une gestion propre de son descripteur.

La prochaine étape consiste à identifier précisément qui construit et démarre l’objet CTutk, puis à cartographier les appels qui activent MQTT, cloud storage et P2P/WebRTC depuis le SDK Tuya.

## 8.12 Pourquoi cette vérification était nécessaire

La présence des bibliothèques IOTC et des fonctions initP2p() ne prouve pas qu’elles sont exécutées sur tous les modèles utilisant ce binaire.

dgiot semble être construit pour plusieurs variantes de produit. Il fallait donc retrouver l’appelant de CTutk::start() et déterminer si ce chemin est réellement celui de la caméra LSC/Tuya étudiée.

## 8.13 Recherche des symboles et des appelants de CTutk

Les symboles de la classe ont été recherchés avec :

```sh
grep -n -E 'CTutk::|<CTutk' \\
  dump/analysis/dgiot.nm.demangled.txt \\
  dump/analysis/dgiot.disasm
```

Les appels à son singleton et à son démarrage ont ensuite été isolés :

```sh
grep -n -B 20 -A 30 \\
  -E 'bl.*<(CTutk::CTutk|CTutk::start|CTutk::init|CTutk::instance|CTutk::ThreadProc)' \\
  dump/analysis/dgiot.disasm
```

Résultat :

CTutk::instance()  0x0006BB80
CTutk::init()      0x0006BBD0
CTutk::start()     0x0006BBD8
CTutk::ThreadProc  0x0006B944

CTutk::start() ne fait qu’appeler CThread::CreateThread(). Son unique appelant significatif se trouve dans CSofia::start() :

```sh
7aee4: bl  6bb80 <CTutk::instance()>
7aee8: bl  6bbd8 <CTutk::start()>
```

## 8.14 Désassemblage de l’orchestrateur CSofia::start()

La fonction a été extraite avec :

```sh
arm-linux-gnueabi-objdump -d -C \\
  --start-address=0x7ac50 \\
  --stop-address=0x7afa0 \\
  "$BIN" \\
  > dump/analysis/functions/csofia-start.asm/csofia-start.asm
```

Le début de la bifurcation est :

```sh
7ad18: ldr r2, [pc, ...]      ; ProductCof_g
7ad1c: ldr r3, [r2, #16]     ; mode produit
7ad20: cmp r3, #3
7ad24: cmp r3, #2
```

Trois chemins apparaissent :

| Mode | Chemin observé |
| :---- | :---- |
| 3 | mode PCBA / test usine |
| 2 | configuration Wi-Fi spécifique puis CTutk::start() |
| autre, avec indicateur Tuya actif | CTuya::init() puis CTuya::start() |

Le chemin Tuya contient :

```sh
7ad78: bl  36084 <CTuya::instance()>
7ad7c: bl  35f70 <CTuya::init()>
...
7ada0: bl  36084 <CTuya::instance()>
7ada4: bl  35f78 <CTuya::start()>
```

Le chemin TUTK est donc une variante alternative du produit, et non une étape automatiquement exécutée après le SDK Tuya.

## 8.15 Vérification de la configuration persistante

Le contenu de l’archive /etc/conf a été examiné sans l’extraire :

```sh
tar tf dump/etc_conf.tar
```

```sh
tar xOf dump/etc_conf.tar etc/conf/product.cof
```

Le fichier sauvegardé contient les paramètres matériels et la section :

```sh
[DEFAULT_SETTING]
language=0
```

Il ne contient pas les paramètres STATION, stationssid ou stationpwd associés au chemin spécifique aperçu dans le binaire.

Surtout, les observations runtime montrent sans ambiguïté :

- initialisation du SDK Tuya ;
- connexion MQTT sur le port 8883 ;
- logs du résolveur et du cloud Tuya ;
- exécution de CTuya::ThreadProc().

Conclusion : sur cette caméra, le chemin actif est CTuya. La pile TUTK/IOTC historique est présente et liée au binaire, mais elle est vraisemblablement inactive dans la configuration courante.

Cette conclusion change la priorité des patchs :

- initP2p() et initp2pServer() ne sont plus les premières cibles ;
- les fonctions P2P/WebRTC du SDK Tuya deviennent prioritaires ;
- supprimer les bibliothèques IOTC du rootfs serait inutile et risqué à ce stade.

## 8.16 Séparation confirmée du RTSP local

La recherche de l’appelant de StartRtspPthread() donne :

COnvif::Start()
  ├── StartRtspPthread()
  ├── StartOnvifPthread()
  └── motor_ctrl()

Commandes utilisées :

```sh
grep -n -B 24 -A 30 \\
  -E 'bl.*<(COnvif::Start|StartRtspPthread)' \\
  dump/analysis/dgiot.disasm
```

Extrait :

```sh
798e4: bl 7960c <StartRtspPthread()>
798f8: bl b0fc8 <StartOnvifPthread>
```

COnvif est construit depuis CTuya::ThreadProc(), mais le serveur RTSP lui-même est une branche locale distincte des fonctions de transfert P2P Tuya.

Cette nuance est importante : il ne faut pas supprimer brutalement tout CTuya::ThreadProc(), car ce thread participe aussi au lancement et au suivi de fonctions locales.

## 8.17 Chaîne réelle d’initialisation du SDK Tuya

La fonction principale du SDK a été extraite dans un fichier dédié :

```sh
arm-linux-gnueabi-objdump -d -C \\
  --start-address=0x44da4 \\
  --stop-address=0x45324 \\
  "$BIN" \\
  > dump/analysis/functions/tuay_sdk_start.asm
```

La séquence observée est :

CTuya::ThreadProc()
  └── tuay_sdk_start()
        ├── IPC_APP_Init_SDK()
        │     ├── tuya_ipc_init_sdk()
        │     └── tuya_ipc_start_sdk()
        ├── attente de tuya_ipc_get_register_status() == 2
        ├── création des flux applicatifs
        ├── TUYA_APP_Enable_P2PTransfer()
        ├── IPC_APP_upload_all_status()
        ├── TUYA_APP_Enable_CloudStorage()
        ├── TUYA_APP_Enable_AI_Detect()
        └── tuya_ipc_upload_skills()

Deux appels de haut niveau sont maintenant identifiés :

```sh
452ac: bl 41c60 <TUYA_APP_Enable_P2PTransfer>
452d4: bl 3924c <TUYA_APP_Enable_CloudStorage>
```

Le premier construit une structure de callbacks puis appelle :

tuya_ipc_tranfser_init()
  └── __p2p_v3_login_init()
        └── tuya_p2p_rtc_init()

Le second appelle directement :

tuya_ipc_cloud_storage_init()

# 9. Stratégie de patch suivante

## 9.1 Première expérience de patch recommandée

La prochaine expérience doit rester graduelle. Elle ne cherchera pas encore à supprimer MQTT, car le SDK attend d’être enregistré avant de poursuivre et plusieurs fonctions locales sont lancées autour de cette séquence.

## Patch A — neutraliser P2P Transfer Tuya

Cible logique :

appel à TUYA_APP_Enable_P2PTransfer à l’adresse virtuelle 0x000452AC

Comportement attendu :

- pas d’initialisation de tuya_ipc_tranfser_init() ;
- pas de tuya_p2p_rtc_init() ;
- pas de threads STUN/relay/signaling associés ;
- MQTT principal encore actif ;
- RTSP et ONVIF conservés.

La valeur de retour est seulement journalisée. Pour simuler un succès propre, l’appel pourrait être remplacé par :

mov r0, #0

## Patch B — neutraliser Cloud Storage

Cible logique :

appel à TUYA_APP_Enable_CloudStorage à l’adresse virtuelle 0x000452D4

Comportement attendu :

- pas d’appel à tuya_ipc_cloud_storage_init() ;
- pas de contrôle cloud storage initialisé ;
- enregistrement local sur carte SD préservé ;
- MQTT principal encore actif.

Le wrapper retourne toujours 0 et son résultat n’est pas utilisé. Un remplacement par mov r0, #0 respecte donc son contrat apparent.

## Pourquoi ne pas couper MQTT immédiatement

tuay_sdk_start() appelle IPC_APP_Init_SDK(), puis attend :

tuya_ipc_get_register_status() == 2

Neutraliser trop tôt le SDK ou MQTT ferait probablement rester le thread dans cette boucle :

```sh
451d4: bl  tuya_ipc_get_register_status
451d8: cmp r0, #2
451dc: bne 451cc
```

Cette attente pourrait empêcher la suite de l’initialisation applicative. Il est donc plus sûr de supprimer d’abord les modules optionnels lancés après l’enregistrement.

## 9.2 Risques et validation runtime

Pour le patch P2P/cloud storage uniquement, les vérifications devront porter sur :

- présence stable du processus dgiot ;
- propriété correcte de /dev/watchdog ;
- absence de reboot sur plusieurs minutes ;
- fonctionnement de rtsp://IP:8554/main et /sub ;
- fonctionnement éventuel d’ONVIF ;
- connexions TCP/UDP restantes ;
- disparition des logs P2P v3, RTC, STUN et cloud storage ;
- maintien probable de la connexion MQTT 8883 à cette étape.

Cette première expérience ne réalisera donc pas encore l’objectif « zéro cloud ». Elle permettra de vérifier que les modules optionnels P2P et cloud storage peuvent être retirés sans déstabiliser la caméra, avant de traiter le cœur MQTT/DNS du SDK.

## 9.3 Correspondance entre adresses virtuelles et offsets fichier

La section .text est décrite ainsi :

```sh
readelf -SW "$BIN" | grep -E '\\.text|\\.rodata'
```

Résultat :

.text  VirtAddr=0x0001A640  FileOff=0x0000A640

Dans cette section :

offset fichier = adresse virtuelle - 0x00010000

Les deux appels correspondent donc à :

| Appel | Adresse virtuelle | Offset fichier |
| :---- | :---- | :---- |
| TUYA_APP_Enable_P2PTransfer | 0x000452AC | 0x000352AC |
| TUYA_APP_Enable_CloudStorage | 0x000452D4 | 0x000352D4 |

Les octets ont été vérifiés sans modifier le fichier :

```sh
xxd -g 4 -s 0x352a0 -l 64 "$BIN"
```

Extraits little-endian :

offset 0x352AC : 6b f2 ff eb  ; bl TUYA_APP_Enable_P2PTransfer
offset 0x352D4 : dc cf ff eb  ; bl TUYA_APP_Enable_CloudStorage

L’instruction ARM proposée pour simuler un retour réussi est :

mov r0, #0

Son encodage ARM little-endian est :

00 00 a0 e3

Ces valeurs sont désormais suffisamment établies pour construire une copie expérimentale du binaire. Le binaire original ne doit pas être modifié directement.

## 9.4 Remplacement runtime sans laisser le watchdog ouvert

Le test doit être effectué depuis la carte SD avant toute reconstruction du SquashFS. Le principal piège n’est pas la vitesse brute du remplacement, mais l’héritage du descripteur /dev/watchdog par telnetd et par le shell telnet.

Un script dédié a donc été préparé :

dump/analysis/swap_to_no_tuya_p2p.sh

Il ferme ses descripteurs watchdog hérités, arrête telnetd, tue l’ancien dgiot, lance immédiatement le binaire patché depuis /usr/bin, puis redémarre telnetd.

Le script doit être invoqué avec exec, afin qu’aucun shell telnet parent ne reste vivant avec un descripteur watchdog :

```sh
exec /mnt/swap_to_no_tuya_p2p.sh
```

La session telnet est volontairement interrompue pendant l’opération. Une nouvelle connexion est établie après le redémarrage de telnetd.

# 10. État actuel de l’enquête

## 10.1 Ce qui est établi

À ce stade, plusieurs points sont établis :

- la caméra expose un flux RTSP local sur 8554 ;
- le processus central est dgiot ;
- dgiot maintient au moins une connexion cloud MQTT/TLS sur 8883 ;
- tuer brutalement dgiot casse la caméra ;
- le rootfs SquashFS est en lecture seule ;
- /etc/conf est persistant et modifiable ;
- product.cof permet d’activer telnet, mais ne fournit pas de hook d’exécution arbitraire ;
- un hook runtime est possible en patchant une commande hardcodée non critique ;
- le watchdog impose de faire les swaps runtime proprement, sans hériter de /dev/watchdog via telnetd ;
- la pile active de cette variante est CTuya, pas prioritairement CTutk ;
- RTSP/ONVIF semblent distincts des modules P2P/cloud storage Tuya, ce qui ouvre la porte à un patch plus fin.

## 10.2 Ce qui reste incertain

Les points suivants restent à valider expérimentalement :

- stabilité longue durée avec le binaire patché ;
- comportement exact de l’application mobile si P2P Transfer est neutralisé ;
- maintien de l’enregistrement local sur carte SD après neutralisation de Cloud Storage ;
- connexions résiduelles après retrait des modules P2P/STUN/relay ;
- faisabilité d’un repack SquashFS sans dépasser les contraintes de taille et de layout flash.

## 10.3 Prochaine étape

La suite logique est de générer une copie expérimentale de dgiot où les appels à TUYA_APP_Enable_P2PTransfer et TUYA_APP_Enable_CloudStorage sont remplacés par un retour succès apparent, puis de tester ce binaire depuis la carte SD avec le script de swap propre qui ferme les file descriptors hérités.

Le firmware ne doit être reconstruit et flashé qu’après validation runtime de cette version.

# 11. Passage au flash persistant via UART et U-Boot

## 11.1. Objectif de cette étape

Jusqu’ici, les patchs de dgiot avaient été testés en runtime, depuis la carte SD ou depuis /mnt, sans remplacer durablement le binaire présent dans le rootfs.

Cette approche avait plusieurs avantages :

- elle évitait de modifier immédiatement la flash ;
- elle permettait de tester le comportement du binaire patché ;
- elle réduisait le risque de brick ;
- elle permettait de revenir au binaire original au reboot.

Mais elle avait aussi une limite évidente : rien n’était persistant côté rootfs. Après redémarrage, la caméra relançait le dgiot original depuis /usr/bin.

L’étape suivante consistait donc à rendre le patch persistant en reconstruisant le rootfs SquashFS, puis en le flashant dans la partition mtd4.

L’objectif n’était pas de reflasher toute la caméra, mais uniquement la partition rootfs :

```text
mtd4: 00550000 00010000 "rootfs"
```

Le layout complet observé était :

```text
mtd0: 00040000 00010000 "bootstrap"
mtd1: 00010000 00010000 "uboot-env"
mtd2: 00040000 00010000 "uboot"
mtd3: 001d0000 00010000 "kernel"
mtd4: 00550000 00010000 "rootfs"
mtd5: 00050000 00010000 "config"
```

Ce layout donne :

```text
rootfs offset = 0x260000
rootfs size   = 0x550000
```

La partition mtd4 fait donc :

0x550000 = 5 570 560 octets

L’image SquashFS reconstruite devait impérativement rester inférieure ou égale à cette taille.

## 11.2. État système minimal obtenu via UART

La caméra a été démarrée avec accès console UART. En envoyant le caractère attendu au moment du boot Linux, il est possible de tomber sur un système minimal sans lancer l’application complète.

Le processus actif observé était alors très réduit :

PID USER       VSZ STAT COMMAND
1   root      1512 S    init
76  root      1032 S <  /sbin/udevd --daemon
97  root      1520 S    -sh
...
120 root      1512 R    ps

Point important : dans cet état, il n’y avait pas de dgiot, pas de daemon, et pas de telnetd.

Cet état est idéal pour préparer une opération sensible, car le système Linux est démarré, mais la partie applicative n’est pas encore active.

En revanche, les outils MTD disponibles dans le rootfs étaient insuffisants :

```sh
for x in flashcp flash_erase mtd_debug nandwrite dd cp cat ls; do
    echo "=== $x ==="
    type "$x" 2>/dev/null
    command -v "$x" 2>/dev/null
    ls -l /bin/"$x" /sbin/"$x" /usr/bin/"$x" /usr/sbin/"$x" 2>/dev/null
done
```

Résultat utile :

=== flashcp ===
flashcp: not found

=== flash_erase ===
flash_erase: not found

=== mtd_debug ===
mtd_debug: not found

=== nandwrite ===
nandwrite: not found

```sh
=== dd ===
dd is /bin/dd
/bin/dd
```

Conclusion : depuis Linux, la caméra ne fournit pas d’outil propre pour effacer et réécrire une partition MTD.

Écrire directement avec dd ou cat vers /dev/mtd4 aurait été une mauvaise idée. Sur une SPI NOR, l’écriture ne peut pas remettre des bits de 0 à 1 sans effacement préalable. Il faut donc utiliser un mécanisme qui effectue bien un erase flash avant l’écriture.

Deux options restaient possibles :

- apporter un binaire externe flashcp / flash_erase compatible ARM ;
- utiliser directement U-Boot et ses commandes sf erase / sf write.

La seconde option a été retenue.

## 11.3. Accès au prompt U-Boot

U-Boot était bien présent sur l’UART :

```text
U-Boot 2010.06 (Sep 08 2021 - 09:21:26)

DRAM:  64 MiB
SF: Got idcode 20 40 17 20 40
flash size         : 8388608
flash sector_size  : 65536
```

Mais le délai d’interruption était configuré à zéro :

```text
Hit any key to stop autoboot:  0
```

Il était donc quasiment impossible d’interrompre le boot de manière normale au clavier.

La méthode retenue a consisté à perturber brièvement la lecture de la SPI flash au moment du boot, comme décrit dans le tutoriel `berobloom/LSCIndoorCameraLocal1080p` :

- https://github.com/berobloom/LSCIndoorCameraLocal1080p

Concrètement, le principe consiste à court-circuiter brièvement deux broches de la flash SPI juste après la mise sous tension. Cela perturbe assez le boot automatique pour récupérer la main sur U-Boot, mais il faut relâcher le court-circuit avant que Linux ou les commandes `sf` aient besoin de relire correctement la flash.

Plusieurs essais ont été nécessaires.

Premier cas d’échec : le court-circuit était maintenu trop longtemps. U-Boot parvenait à charger le kernel, mais le kernel ne pouvait plus lire la flash :

```text
m25p80 spi0.0: unrecognized JEDEC id bytes: ff, ff, ff
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
```

Interprétation : la perturbation SPI était encore active au moment où Linux essayait de monter le rootfs.

Deuxième cas d’échec : la perturbation était trop précoce ou trop violente, ce qui faisait tomber le SoC dans son boot ROM :

```text
ROM:    Use nor flash.
ROM:    Xmodem start
ROM:    Please upload firmware using Xmodem
ROM:    Waiting...
```

Ce mode n’a pas été utilisé, car il attend vraisemblablement un format d’image complet ou propriétaire. Envoyer un rootfs SquashFS isolé à ce stade aurait été dangereux.

Le bon compromis a finalement permis d’obtenir le prompt U-Boot :

```text
U-Boot>
```

Une fois au prompt, il faut impérativement relâcher toute perturbation sur la flash SPI avant d’utiliser les commandes sf.

## 11.4. Vérification des commandes disponibles dans U-Boot

La commande help a confirmé la présence des fonctions nécessaires :

```sh
fatload - load binary file from a dos filesystem
fatls   - list files in a directory
mmc     - MMC sub system
sf      - SPI flash sub-system
loady   - load binary file over serial line (ymodem mode)
tftpboot- boot image via network using TFTP protocol
saveenv - save environment variables to persistent storage
```

La présence de fatload et sf est importante :

- fatload permet de charger une image depuis la carte SD FAT32 en RAM ;
- sf erase permet d’effacer proprement une zone de la SPI NOR ;
- sf write permet d’écrire l’image depuis la RAM vers la flash ;
- sf read et cmp.b permettent de relire et comparer la flash après écriture.

La carte SD était correctement lisible depuis U-Boot :

```sh
U-Boot> fatls mmc 0:1
            system volume information/
            dcim/
     2046   swap_control.sh
      100   swap_control.log
        0   dgiot_control.stdout.log
       27   product.cof
  7403712   dgiot_nocloud.bin
  7403712   dgiot_no_tuya_p2p.bin
     2066   swap_to_no_tuya_p2p.sh
  5246976   mtd4_rootfs_no_tuya_p2p.squashfs
```

8 file(s), 2 dir(s)

L’image à flasher était donc :

mtd4_rootfs_no_tuya_p2p.squashfs

Sa taille était :

5 246 976 octets = 0x501000

Ce qui reste inférieur à la taille maximale de mtd4 :

0x501000 < 0x550000

## 11.5. Vérification de l’environnement U-Boot

La commande printenv a confirmé le boot layout :

```sh
bootargs=console=ttyS0,115200 mem=36M quiet root=/dev/mtdblock4 rootfstype=squashfs mtdparts=spi_flash:256k(bootstrap),64k(uboot-env),256k(uboot),1856k(kernel),5440k(rootfs),320k(config)
```

```sh
bootcmd=sf probe 0; sf read 0xA1000000 0x90000 0x1d0000; bootm
```

```sh
bootdelay=0
baudrate=115200
stdin=serial
stdout=serial
stderr=serial
```

Cela confirme que :

- le kernel est lu depuis l’offset 0x90000 ;
- sa taille est 0x1d0000 ;
- le rootfs est monté depuis /dev/mtdblock4 ;
- le rootfs attendu est un SquashFS ;
- la partition rootfs commence donc juste après le kernel, à 0x260000.

Calcul :

0x090000 + 0x1d0000 = 0x260000

C’est bien l’offset utilisé pour flasher le nouveau rootfs.

## 11.6. Flash du rootfs SquashFS via U-Boot

Avant toute écriture, la flash SPI a été reprobe :

U-Boot> sf probe 0
master [ctl : mem] = [0 : 0]
SF: Got idcode 20 40 17 20 40
use default flash ops...
spi_flash_probe_default multi wire open flag is 0
found speed : delay = 50000000 ;1
8192 KiB default_flash at 0:0 is now current device

L’ID JEDEC correct est :

20 40 17 20 40

C’est un point critique : aucun erase ni write ne doit être lancé si la flash répond avec ff ff ff ff ff.

L’image SquashFS a ensuite été chargée en RAM à l’adresse 0xA1000000 :

U-Boot> fatload mmc 0:1 0xA1000000 mtd4_rootfs_no_tuya_p2p.squashfs
reading mtd4_rootfs_no_tuya_p2p.squashfs

```sh
5246976 bytes read
```

U-Boot a automatiquement défini la variable filesize :

```sh
U-Boot> printenv filesize
filesize=501000
```

Une checksum CRC32 a été calculée sur l’image chargée en RAM :

U-Boot> crc32 0xA1000000 ${filesize}
CRC32 for a1000000 ... a1500fff ==> 63290b21

La zone rootfs a ensuite été effacée :

U-Boot> sf erase 0x260000 0x550000

L’effacement s’est fait par secteurs SPI de 64 KiB, de l’offset 0x260000 à 0x7AFFFF, ce qui correspond exactement à la partition mtd4.

Puis l’image a été écrite :

U-Boot> sf write 0xA1000000 0x260000 ${filesize}

Pour vérifier l’écriture, la flash a été relue en RAM à une autre adresse :

U-Boot> sf read 0xA1800000 0x260000 ${filesize}

Puis comparée à l’image source encore présente en RAM :

U-Boot> cmp.b 0xA1000000 0xA1800000 ${filesize}
Total of 5246976 bytes were the same

Cette ligne valide l’écriture :

RAM source == flash relue

Le flash de mtd4 est donc correct.

## 11.7. Modification du bootdelay U-Boot

L’environnement U-Boot affichait initialement :

```sh
bootdelay=0
```

Ce délai rendait l’accès au prompt très pénible et imposait d’utiliser une méthode de glitch SPI pour interrompre le boot.

Comme U-Boot dispose d’une partition dédiée à son environnement :

```text
mtd1: 00010000 "uboot-env"
```

et que la commande saveenv est disponible, le délai de boot a été rendu persistant :

```sh
setenv bootdelay 5
setenv filesize
saveenv
reset
```

La suppression de filesize avant saveenv évite simplement de persister une variable temporaire issue du fatload.

L’objectif est qu’au prochain démarrage, U-Boot laisse une fenêtre de 5 secondes :

Hit any key to stop autoboot:  5

Cela transforme l’accès U-Boot en opération normale via UART, sans avoir à perturber physiquement la flash SPI à chaque fois.

Précaution importante : seules les variables strictement nécessaires ont été modifiées. Les variables suivantes n’ont pas été changées :

bootcmd bootargs mtdparts

Elles étaient cohérentes avec le layout de la flash.

## 11.8. Boot après flash

Après reboot, le kernel démarre correctement :

Starting kernel ...

Les scripts init sont exécutés :

starting pid 65, tty '': '/etc/init.d/rcS'
[RCS]: /etc/init.d/S01udev
Starting udev:      [ OK ]
[RCS]: /etc/init.d/S02init_rootfs
[RCS]: /etc/init.d/S03network

Puis l’application démarre :

start
ver: 7.6.32

Le binaire dgiot lit la configuration, récupère les informations de licence depuis /etc/conf/deviceinfo, initialise les composants audio/vidéo, détecte le capteur MIS2006, démarre les threads internes et nourrit le watchdog.

Les threads observés incluent :

Threads:
               Name            PID  Prior State
_______________________________________________________
                    Main        124   64  Normal
                 FeedDog        127   50  Normal
            TimerManager        142   50  Normal
          IndicaotrLight        143   50  Normal
                  Pooled        144   50  Normal
            AudioManager        152   50  Normal
             AudioPrompt        153   50  Normal

Point important : le thread FeedDog est actif, et le watchdog est bien kické. La caméra ne reboot donc pas immédiatement.

Cela valide une partie importante du test :

- rootfs flashé : OK
- kernel : OK
- mount SquashFS : OK
- dgiot : OK
- watchdog : OK

## 11.9. Résultat inattendu : plus de RTSP

Malgré un boot correct et un watchdog alimenté, le flux RTSP local ne fonctionne plus.

La vérification réseau sur la caméra montre :

```sh
# netstat -tunlp 2>/dev/null
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
tcp        0      0 0.0.0.0:6668            0.0.0.0:* LISTEN      124/dgiot
tcp        0      0 0.0.0.0:23              0.0.0.0:* LISTEN      136/telnetd
```

Puis :

```bash
# netstat -an 2>/dev/null | grep -E '8554|554|80|6667|8883|1443'
```

ne retourne rien pour 8554, 554 ou 80.

Conclusion :

le serveur RTSP n’est pas lancé

Il ne s’agit donc pas d’un problème côté VLC, Home Assistant ou réseau local. Le port 8554 n’est simplement plus exposé par dgiot.

Le seul service applicatif visible est :

0.0.0.0:6668 LISTEN 124/dgiot

Des erreurs Tuya apparaissent également :

```sh
[01-01 18:15:01-- TUYA Err][app_agent.c:834] sendto Failed,len:172 ret:-1,errno:-18 port:6667
```

Ces logs suggèrent que dgiot tourne, mais reste dans un état réseau / provisioning / agent Tuya incomplet, ou que la séquence applicative qui démarre ONVIF / RTSP n’est plus atteinte.

## 11.10. Interprétation de l’échec du patch no_tuya_p2p

L’image flashée contenait le binaire :

dgiot_no_tuya_p2p.bin

Ce binaire neutralisait deux appels haut niveau identifiés dans la séquence Tuya :

TUYA_APP_Enable_P2PTransfer

TUYA_APP_Enable_CloudStorage

L’hypothèse initiale était que ces fonctions étaient optionnelles et situées après l’initialisation locale. Le comportement attendu était donc :

- RTSP local : conservé
- watchdog : conservé
- P2P Tuya : neutralisé
- cloud storage : neutralisé
- MQTT principal : possiblement encore actif

Le résultat réel est différent :

- watchdog : OK
- boot : OK
- dgiot : OK
- RTSP local : KO

Cela montre que ces appels, ou leur environnement immédiat, ne sont pas aussi optionnels qu’ils en avaient l’air lors de l’analyse statique.

Plusieurs explications sont possibles :

- TUYA_APP_Enable_P2PTransfer initialise aussi des structures de callbacks utilisées indirectement par le chemin RTSP ou ONVIF.
- La fonction neutralisée participe à une séquence globale d’initialisation applicative, même si son nom suggère seulement du P2P.
- La valeur de retour simulée n’est pas suffisante pour reproduire les effets de bord attendus.
- La branche qui démarre COnvif::Start() ou StartRtspPthread() dépend d’un état global modifié par ces fonctions.

Le binaire reste vivant, mais ne passe jamais dans la phase qui expose les services locaux.

Cette expérience invalide donc la stratégie consistant à neutraliser directement ces wrappers haut niveau.

## 11.11. Bilan de cette étape

Ce test est un échec fonctionnel pour le RTSP, mais une réussite expérimentale importante.

Ce qui est validé :

- Accès U-Boot via UART : OK
- Lecture SD FAT32 depuis U-Boot : OK
- Chargement rootfs en RAM via fatload : OK
- Écriture SPI via sf erase / sf write : OK
- Vérification par sf read / cmp.b : OK
- Boot sur rootfs modifié : OK
- Watchdog applicatif : OK
- Modification bootdelay U-Boot : OK

Ce qui échoue :

- RTSP local après patch no_tuya_p2p : KO

Ce que l’on apprend :

- Le patch no_tuya_p2p est trop agressif ou trop haut niveau.
- Il ne bricke pas la caméra.
- Il ne casse pas le watchdog.
- Mais il empêche le lancement du serveur RTSP local.

Conclusion intermédiaire :

La frontière de patch doit être déplacée.

Il ne faut probablement pas neutraliser directement TUYA_APP_Enable_P2PTransfer ou TUYA_APP_Enable_CloudStorage dans cette version. Une approche plus sûre consiste à revenir à un binaire plus conservateur, par exemple :

dgiot_nocloud.bin

c’est-à-dire :

- conserver le hook /etc/conf/x ;
- conserver les routes blackhole appliquées depuis /etc/conf ;
- éventuellement conserver certains patchs de chaînes DNS/domaines ;
- ne pas neutraliser les fonctions haut niveau P2P/cloud storage.

La stratégie réseau par route blackhole est moins élégante qu’une suppression propre du P2P dans le binaire, mais elle avait l’avantage de préserver le RTSP local lors des essais runtime.

## 11.12. Prochaine étape

La prochaine étape logique est un rollback contrôlé vers une image rootfs plus conservative.

Objectif :

rootfs persistant avec dgiot_nocloud.bin

et non plus :

rootfs persistant avec dgiot_no_tuya_p2p.bin

Procédure de flash identique :

```sh
fatload mmc 0:1 0xA1000000 <rootfs_conservateur>.squashfs
printenv filesize
crc32 0xA1000000 ${filesize}

sf probe 0
sf erase 0x260000 0x550000
sf write 0xA1000000 0x260000 ${filesize}

sf read 0xA1800000 0x260000 ${filesize}
cmp.b 0xA1000000 0xA1800000 ${filesize}

reset
```

Après boot, les critères de validation seront :

1. dgiot démarre ;
2. FeedDog tourne ;
3. pas de reboot watchdog ;
4. port 8554 en écoute ;
5. RTSP /main et /sub fonctionnels ;
6. routes blackhole appliquées ;
7. connexions cloud restantes documentées.

Commande de vérification RTSP côté caméra :

```sh
netstat -tunlp 2>/dev/null | grep -E '8554|554|80|6668|8883|1443'
```

Critère attendu :

0.0.0.0:8554 LISTEN

Si cette version conserve le RTSP, elle deviendra la première version persistante réellement exploitable.

# 12. Conclusion : Caméra locale sous contrôle

Le pari est réussi : nous disposons désormais d'une caméra LSC/Tuya parfaitement fonctionnelle en local, tout en ayant neutralisé son besoin de "téléphoner maison".

Le passage d'une approche "brute" (blocage réseau externe, qui a provoqué des instabilités) à une approche "chirurgicale" (patch binaire de la fonction gw_p2p_mqtt_data_cb) a été l'élément déterminant. En interceptant le signaling RTC à sa source, nous avons pu supprimer les communications indésirables sans casser les dépendances logicielles critiques (watchdog, RTSP, threads système) qui assuraient la stabilité du binaire dgiot.

Cette autopsie nous a permis de valider plusieurs points clés :

1. **La gestion du watchdog est prioritaire :** toute modification système doit impérativement préserver l'alimentation du FeedDog, sous peine de reboot cyclique.
2. **Le patch applicatif est plus robuste que le filtrage réseau :** bloquer les IP cloud est incertain (résolution dynamique, changement de CDN), alors qu'ignorer les messages de signaling au niveau applicatif est définitif.
3. **La persistance est maîtrisable :** grâce à l'accès U-Boot, la modification de la partition mtd4 via un rootfs personnalisé permet de sécuriser le patch de manière durable.

La caméra, libérée de son écosystème cloud, est maintenant intégrée de façon stable au Homelab. Elle offre un flux RTSP fiable et devient une brique autonome de surveillance, sans compromis sur la confidentialité.

# Annexes

## Annexe A — Commandes FortiGate

Sniffer tout le trafic de la caméra :

```sh
diagnose sniffer packet any 'host 192.168.1.12' 4 0 a
```

Sniffer le RTSP :

```sh
diagnose sniffer packet any 'host 192.168.1.12 and port 8554' 4 0 a
```

Sniffer MQTT/TLS cloud :

```sh
diagnose sniffer packet any 'host 192.168.1.12 and port 8883' 4 0 a
```

Chercher une session FortiGate :

```sh
diagnose sys session filter clear
diagnose sys session filter src 192.168.1.12
diagnose sys session list
diagnose sys session filter clear
```

Chercher par port :

```sh
diagnose sys session filter clear
diagnose sys session filter dport 8883
diagnose sys session list
diagnose sys session filter clear
```

## Annexe B — Variante de route blackhole

Si BusyBox l’accepte :

```sh
route del -host 3.124.225.12 2>/dev/null
route add -host 3.124.225.12 dev lo
```

Avantage :

pas d’ARP inutile vers une IP LAN inexistante.

Inconvénient :

pas forcément supporté par la version BusyBox/route embarquée.

## Annexe C — Inventaire système et images firmware

## Annexe C.1 — Inventaire du système en fonctionnement

En complément des images flash, un instantané du système a été collecté :

```sh
mkdir -p /mnt/dump/sysinfo
```

```sh
cat /proc/mtd > /mnt/dump/sysinfo/proc_mtd.txt
cat /proc/mounts > /mnt/dump/sysinfo/proc_mounts.txt
cat /proc/cmdline > /mnt/dump/sysinfo/proc_cmdline.txt
cat /proc/cpuinfo > /mnt/dump/sysinfo/proc_cpuinfo.txt
cat /proc/meminfo > /mnt/dump/sysinfo/proc_meminfo.txt
ps > /mnt/dump/sysinfo/ps.txt
mount > /mnt/dump/sysinfo/mount.txt
df -h > /mnt/dump/sysinfo/df_h.txt
ifconfig -a > /mnt/dump/sysinfo/ifconfig_a.txt 2>&1
netstat -tunp > /mnt/dump/sysinfo/netstat_tunp.txt 2>&1
```

Ces informations permettent de relier l’analyse statique à la réalité du runtime :

- partitions effectivement montées ;
- arguments transmis au noyau ;
- mémoire disponible ;
- processus actifs ;
- interfaces et connexions réseau ;
- rôle persistant de /etc/conf et de la carte SD.

## Annexe D : Procédure de flash

```sh
fatload mmc 0:1 0xA1000000 <nom_fichier>.squashfs
printenv filesize
crc32 0xA1000000 ${filesize}

sf probe 0
sf erase 0x260000 0x550000
sf write 0xA1000000 0x260000 ${filesize}

sf read 0xA1800000 0x260000 ${filesize}
cmp.b 0xA1000000 0xA1800000 ${filesize}

reset
```

## Annexe D.1 — Identification des images sur la machine d’analyse

Une fois les fichiers transférés sur le PC, leur type a été identifié :

```sh
file *.bin
binwalk *.bin
```

Résultats :

```text
mtd3_kernel.bin : image U-Boot legacy uImage, Linux 4.9.129, ARM
mtd4_rootfs.bin : SquashFS 4.0, little-endian, compression XZ
mtd5_config.bin : système de fichiers JFFS2
```

La topologie du firmware est donc :

```text
bootstrap
  → environnement U-Boot
  → U-Boot
  → kernel
  → rootfs SquashFS en lecture seule
  → partition de configuration JFFS2 modifiable
```

Les métadonnées montrent également deux générations différentes :

- kernel daté du 29 octobre 2022 ;
- rootfs SquashFS créé le 12 avril 2023.

Cette différence suggère que le firmware applicatif a été assemblé plus tard autour d’un noyau déjà existant.

## Annexe D.2 — Précaution concernant l’environnement U-Boot

Le fichier mtd1_uboot-env.bin semble contenir des données lisibles directement :

```sh
strings -a mtd1_uboot-env.bin
```

Il peut révéler :

```sh
bootargs
mtdparts
console
root=
init=
bootcmd
```

Cette partition n’a pas été modifiée. L’environnement U-Boot est une zone sensible : une erreur peut empêcher le démarrage bien avant que Linux ou telnet soient disponibles.

## Annexe E — Photos de la carte et de la flash
