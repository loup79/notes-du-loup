---
title: Debian - ZoneMinder
description: Installation de ZoneMinder pour les caméras.
authors: 
  - G.Leloup
date: 2026-12-03
categories: 
  - Debian
---

## Installation

ZoneMinder est un gestionnaire de caméras.

Installer _zoneminder_ depuis l'outil _synaptic_ de Debian.

Ensuite se connecter sur _mariadb_ et créer la Bdd _zm_ comme suit :

```bash
CREATE DATABASE zm;

CREATE USER 'zmuser'@'localhost'
IDENTIFIED BY 'MotDePasseTresSolide';

GRANT ALL PRIVILEGES ON zm.* TO 'zmuser'@'localhost';

FLUSH PRIVILEGES;
EXIT;
```

Initialiser la Bdd _zm_ en créant ses tables comme suit :

```bash
sudo mariadb -u zmuser -p zm < /usr/share/zoneminder/db/zm_create.sql
```

Configurer les permissions :

```bash
sudo chgrp www-data /etc/zm/zm.conf
sudo adduser www-data video
```

Configurer Apache :

```bash
sudo a2enconf zoneminder
sudo a2enmod cgi
sudo a2enmod rewrite
sudo a2enmod headers
sudo a2enmod expires

sudo systemctl reload apache2
```

<!-- more -->

Editer le fichier php.ini :

```bash
sudo nano /etc/php/8.4/apache2/php.ini
```

et configurer la valeur du _date.timezone_ sur _Europe/Paris_.

Pour finir, redémarrer Apache :

```bash
sudo systemctl restart apache2
```

Mot de passe dans /etc/zm/zm.conf :

Remplacer sur la ligne _ZM_DB_PASS_ la valeur _zmpass_ par le MDP "MotDePasseTresSolide" entré ci-dessus sous mariadb.

### Démarrage auto de ZoneMinder

```bash
sudo systemctl enable zoneminder
sudo systemctl restart zoneminder
sudo systemctl status zoneminder
```

En cas d'échec de démarrage, vérifier la présence des modules Perl _libdatetime-locale-perl_ et _libdatetime-timezone-perl_, à défaut installer ceux-ci comme suit :

```bash
sudo apt install libdatetime-locale-perl
sudo apt install libdatetime-timezone-perl
```

### Accès à ZoneMinder

Utiliser l'URL : `http://IP_DU_SERVEUR/zm`

**Fin.**
