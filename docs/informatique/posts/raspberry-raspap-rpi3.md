---
title: "Raspberry - RaspAP"  
description: Création d'une borne Wi-Fi avec RaspAP.  
authors:   
  - G.Leloup  
date: 2026-12-16 
categories:  
  - Raspberry
---

## Préparation

Utiliser l'outil _Raspberry Pi Imager_ pour installer une version _Raspberry PI OS Lite (32-bit)_.

Configurer le nom d'hôte, la localisation, le compte utilisateur et activer l'accès SSH distant.

Ne pas configurer la partie connexion Wi-Fi.

Raccorder le Raspberry depuis son interface _eth0_ sur le switch situé derrière le pare-feu _OPNsense_ et le démarrer.

Se connecter ensuite en SSH.

Mettre à jour le système :

```bash
sudo apt update
sudo apt full-upgrade
sudo reboot
sudo apt autoremove --purge
```

Une fois fait, lancer l'outil _raspi-config_ pour configurer le pays.

```bash
sudo raspi-config
```

-> Localisation Options -> L4 WLAN Country -> FR France -> OK -> OK -> Finish

## Installation de RaspAP

Lancer la commande suivante :

```bash
curl -sL https://install.raspap.com | bash
```

Pas besoin de valider les installations d'OpenVPN, RestAPI, WireGuard et VPN provider.

Une fois l'installation terminée il est possible de se connecter sur l'interface Web de RaspAP :

`http://IP-eth0`

Se rappeler des mofifications au niveau de NetworkManager, RaspAP étant géré par systemd-networkd _(conflit)_.

<!-- more -->

```bash
sudo nmcli connection show --active
sudo nmcli connection modify "Wired connection 1" connection.autoconnect no
sudo nmcli connection down "Wired connection 1"
sudo systemctl disable NetworkManager
```

Relancer systemd-netword et contrôler :

```bash
sudo networkctl reload
sudo networkctl reconfigure br0
sudo networkctl status br0
ip -br addr
ip route
bridge link
```

Retour de ip route :

```markdown
default via ip-OPNsense-lan dev br0 proto static 
192.168.x.0/24 dev br0 proto kernel scope link src ip-raspap
```

Modifier aussi le fichier /etc/resolv.conf pour la configuration DNS :

```markdown
nameserver 192.168.x.y  # IP par exemple d'OPNsense côté LAN
nameserver 1.1.1.1
nameserver 8.8.8.8
```

Contenu du fichier /etc/systemd/network/raspap-bridge-br0.netdev :

```markdown
[NetDev]
Name=br0
Kind=bridge
```

Contenu du fichier /etc/systemd/network/raspap-br0-member-eth0.network :

```markdown
[Match]
Name=eth0

[Network]
Bridge=br0
```

Créer si nécessaire manuellement le fichier /etc/systemd/network/raspap-br0.network :

```markdown
[Match]
Name=br0

[Network]
Address=192.168.x.z/24  # IP du raspberry
Gateway=192.168.x.y # IP par exemple d'OPNsense côté LAN
DNS=192.168.x.y # IP par exemple d'OPNsense côté LAN
ConfigureWithoutCarrier=yes
```

Penser à également désactiver le service dnsmasq puisque c'est OPNsense qui gère le DHCP et le DNS :

```bash
sudo systemctl stop dnsmasq
sudo systemctl mask dnsmasq
```

## Réglages depuis l'interface Web

Menu Point d'accès  
\- Onglet De base  
Interface : wlan0 (AP, Client)  
SSID : Ex. wifirasp  
Mode sans fil : 802.11g - 2.4GHz  
Chaîne : Ex. 6

\- Onglet Sécurité  
Type de sécurité : WPA2  
Type de cryptage : TKIP+CCMP  
802.11w : Handicapés  
Clé pré-partagée (PSK) : mot-de-passe

\- Onglet Avancé  
Sélectionner Mode AP ponté  
Adresse IP statique : IP du Raspberry  
Netmask / CIDR : 24  
Passerelle : IP OPNsense côté LAN  
Serveur DNS : IP OPNsense côté LAN  
Sélectionner Intervalle entre les balises : 100  
Code pays : France FR

## Cdes utiles pour dépannage

Sur le Raspberry :

```bash
ip -br addr
ip route
ip -d link show br0
bridge link
```

## Sauvegarde

Installer l'outil rpi-clone comme suit :

```bash
curl https://raw.githubusercontent.com/geerlingguy/rpi-clone/master/install | sudo bash
```

Plugger sur le Raspberry la Sd Card insérée dans l'adaptateur clé USB.

Vérifier le stockage du Raspberry :

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINTS
```

Il devrait apparaître un nouveau disque sda.

Sauvegarde sur la Sd Card insérée dans l'adaptateur clé USB :

```bash
sudo rpi-clone sda
```

Vérification de la sauvegarde :

```bash
lsblk -o NAME,SIZE,MODEL,FSTYPE,MOUNTPOINTS
sudo fdisk -l
```

Retour normal pour la Cde lsblk :

```markdown
NAME         SIZE MODEL        FSTYPE MOUNTPOINTS
loop0        920M              swap   
sda         14,8G Mass-Storage        
├─sda1       512M              vfat   
└─sda2      14,3G              ext4   
mmcblk0     14,8G                     
├─mmcblk0p1  512M              vfat   /boot/firmware
└─mmcblk0p2 14,3G              ext4   /
zram0        920M              swap   [SWAP]
```

**Fin.**
