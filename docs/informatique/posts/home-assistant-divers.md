---
title: "Home Assistant - Divers"  
description: Configurations diverses de Home Assistant.  
authors:   
  - G.Leloup  
date: 2026-12-15 
categories:  
  - Home Assistant
---

## Z83-4 problème du Wi-Fi

La réparation du Wi-Fi nécessite un accès SSH sur l'OS Home Assistant avec utilisation du port 22222.

### Accès SSH complet sur l'OS

Générer sur le PC distant une paire de clés publique et privée :

```bash
ssh-keygen -t ed25519 -C 'user@hostname'
```

Les clés sont généralement créées dans le dossier _.ssh_ de l'utilisateur principal du PC distant.

Copier ensuite le contenu de la clé publique _/user/.ssh/id_ed25519.pub_ dans un fichier nommmé _authorized_keys_ à la racine d'une clé USB dont le volume doit être nommé _CONFIG_.

Insérer la clé USB sur le Z83-4 et copier le fichier _authorized_keys_ dans le dossier _/root/.ssh/_ à l'aide de la Cde :

```bash
ha os import
```

On peut aussi redémarrer le Z83-4 avec la clé USB branchée pour une prise en compte de la clé SSH publique.

La connexion SSH devient alors possible comme ceci :

```bash
ssh root@ip-du-z83 -p 22222
```

### Fuseau horaire et locale

Les configurer comme suit :

```bash
timedatectl set-timezone Europe/Paris
```

```bash
ha > login
localectl set-keymap fr
```

ou si connecté à distance port 22222 :

```bash
localectl set-keymap fr
```

### Fichier NVRAM

Puce wifi = Broadcom BCM4345/6

Fichiers _brcmfmac43455-sdio.txt_ et _brcmfmac43455-sdio.clm_blob_ récupérés sur l'image ISO d'Ubuntu du Z83-4.

Importer ensuite depuis le PC distant les fichiers dans le dossier **persistant** _/mnt/overlay/firmware/brcm/_ du Z83-4 :

```bash
scp -O -P 22222 C:\Users\user\Downloads\brcmfmac43455-sdio.txt root@192.168.1.45:/mnt/overlay/firmware/brcm/brcmfmac43455-sdio.txt
scp -O -P 22222 C:\Users\user\Downloads\brcmfmac43455-sdio.clm_blob root@192.168.1.45:/mnt/overlay/firmware/brcm/brcmfmac43455-sdio.clm_blob
```

Contenu du dossier :

```bash
ls -l /mnt/overlay/firmware/brcm/
```

Retour :

```markdown
ls -l /mnt/overlay/firmware/brcm/
total 1253
-rw-r--r--    1 root     root        643651 Dec  9 17:23 brcmfmac43455-sdio.MINIX-NEO Z83-4.bin
-rw-r--r--    1 root     root          2510 Dec 11 10:06 brcmfmac43455-sdio.MINIX-NEO Z83-4.txt
-rw-r--r--    1 root     root          1883 Dec 14 13:09 brcmfmac43455-sdio.Raspberry Pi Foundation-Raspberry Pi 4 Model B.txt
-rw-r--r--    1 root     root          1883 Dec 14 13:09 brcmfmac43455-sdio.Raspberry Pi Foundation-Raspberry Pi Compute Module 4.txt
-rw-r--r--    1 root     root        600487 Dec 14 15:48 brcmfmac43455-sdio.bin
-rw-r--r--    1 root     root         14036 Dec 14 16:05 brcmfmac43455-sdio.clm_blob
-rw-r--r--    1 root     root          1884 Dec 14 13:09 brcmfmac43455-sdio.raspberrypi,3-model-a-plus.txt
-rw-r--r--    1 root     root          1884 Dec 14 13:09 brcmfmac43455-sdio.raspberrypi,3-model-b-plus.txt
-rw-r--r--    1 root     root          1883 Dec 14 13:09 brcmfmac43455-sdio.raspberrypi,4-compute-module.txt
-rw-r--r--    1 root     root          1883 Dec 14 13:09 brcmfmac43455-sdio.raspberrypi,4-model-b.txt
-rw-r--r--    1 root     root          1883 Dec 14 13:09 brcmfmac43455-sdio.raspberrypi,5-compute-module.txt
-rw-r--r--    1 root     root          1883 Dec 14 13:09 brcmfmac43455-sdio.raspberrypi,5-model-b.txt
-rw-r--r--    1 root     root          1883 Dec 14 13:09 brcmfmac43455-sdio.raspberrypi,500.txt
-rw-r--r--    1 root     root          1686 Dec 15 12:01 brcmfmac43455-sdio.txt
```

Les autres fichiers sont des copies provenant du dossier _/usr/lib/firmware/brcm/ du Z83-4_.

Modifier le contenu de _brcmfmac43455-sdio.txt_ comme suit pour une prise en compte du pays :

```bash
sed -i 's/^ccode=.*/ccode=FR/; s/^regrev=.*/regrev=0/' /mnt/overlay/firmware/brcm/brcmfmac43455-sdio.txt
```

<!-- more -->

### Fichier cmdline.txt

Le fichier qui ne contient par défaut que _console=tty0_ doit montrer sur une seule ligne le contenu suivant :

```bash
cat /mnt/boot/cmdline.txt
```

Retour :

```markdown
console=tty0 firmware_class.path=/mnt/overlay/firmware brcmfmac.roamoff=1 brcmfmac.feature_disable=0xa2000
```

Exemple d'ajout du paramètre "firmware_class.path=/mnt/overlay/firmware" :

```bash
sed -i 's/$/ firmware_class.path=\/mnt\/overlay\/firmware/' /mnt/boot/cmdline.txt
```

Exemple pour son retrait :

```bash
sed -i 's/ firmware_class\.path=\/mnt\/overlay\/firmware//g' /mnt/boot/cmdline.txt
```

### Création de la connexion Wi-Fi

Procéder ainsi :

```bash
nmcli connection add type wifi con-name "nom-ssid-wifi" ifname wlan0 ssid "nom-ssid-wifi" \
  connection.autoconnect yes \
  wifi-sec.key-mgmt wpa-psk \
  wifi-sec.psk-flags 0 \
  wifi-sec.psk "MOT_DE_PASSE"
```

Si tout se passe bien, le reboot du Z83-4 activera automatiquement la connexion Wi-Fi :

```bash
nmcli con show
```

Retour :

```markdown
NAME               UUID                                  TYPE      DEVICE
Supervisor enp1s0  2f521ea3-c65b-37b7-...  ethernet  enp1s0
Supervisor wlan0   137d52ff-0d83-4822-...  wifi      wlan0
lo                 96c16b1a-3730-4c4b-...  loopback  lo
```

Le nom _Supervisor wlan0_ correspond au _nom-ssid-wifi_ ci-dessus et l'interface Web de Home Assistant doit montrer la connexion comme étant activée depuis le menu :  
Paramètres -> Système -> Réseau - wlan0 -> Wi-Fi

### Cdes utiles pour tests

```bash
nmcli con show
nmcli connection delete "nom-ssid-wifi" 2>/dev/null
nmcli con up "nom-ssid-wifi"
nmcli --ask device wifi connect "nom-ssid-wifi" ifname wlan0
nmcli device status
```

**Fin.**
