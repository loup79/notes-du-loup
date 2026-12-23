---
title: "Debian - GLPI"  
description: Installation de GLPI 12.0.3.  
authors:   
  - G.Leloup  
date: 2026-12-21 
categories:  
  - Debian
---

## GLPI

### Préparation Debian

L'installation de GLPI se fera sur une VM Debian 13 minimaliste créée sur un serveur Proxmox.

Mettre à jour la VM Debian 13 :

```bash
sudo apt update && sudo apt upgrade
```

Mettre à jour son fuseau horaire :

```bash
timedatectl set-timezone Europe/Paris
timedatectl
```

Configurer son nom d'hôte :

```bash
hostnamectl set-hostname vm-glpi
```

Installer un socle LAMP de base :

```bash
sudo apt-get install apache2 mariadb-server php8.4-fpm
```

Ajouter les extensions PHP nécessaires à GLPI :

```bash
sudo apt install php8.4-{curl,gd,intl,mysql,zip,bcmath,mbstring,xml,bz2,opcache}
```

<!-- more -->

Activer les services associés :

```bash
sudo systemctl enable --now apache2
sudo systemctl enable --now mariadb
sudo systemctl enable --now php8.4-fpm
```

Une fois fini, vérifier les versions installées :

```bash
php -v
mariadb --version
apache2 -v
```

### Configuration PHP

Créer le fichier /etc/php/8.4/fpm/conf.d/99-glpi.ini :

```bash
sudo nano /etc/php/8.4/fpm/conf.d/99-glpi.ini
```

et entrer le contenu suivant :

```markdown
memory_limit = 256M
upload_max_filesize = 20M
post_max_size = 20M
max_execution_time = 300
max_input_vars = 5000
date.timezone = Europe/Paris

session.cookie_httponly = 1
session.cookie_samesite = Lax

opcache.enable = 1
opcache.memory_consumption = 128
opcache.max_accelerated_files = 10000
opcache.revalidate_freq = 60
```

Copier également ce fichier dans le dossier _cli_ :

```bash
sudo cp /etc/php/8.4/fpm/conf.d/99-glpi.ini /etc/php/8.4/cli/conf.d/
```

Redémarrer le service php8.4-fpm :

```bash
systemctl restart php8.4-fpm
```

### Configuration MariaDB

Sécuriser MariaDB :

```bash
sudo mariadb-secure-installation
```

Utiliser les réponses suivantes pour la Cde ci-dessus :  
\- Enter current password for root (enter for none): _Enter_  
\- Switch to unix_socket authentication [Y/n] _n_  
\- Change the root password? [Y/n] _y_  
\- Remove anonymous users? [Y/n] _y_  
\- Disallow root login remotely? [Y/n] _y_  
\- Remove test database and access to it? [Y/n] _y_  
\- Reload privilege tables now? [Y/n] _y_

Génèrer un MDP aléatoire pour l'accès à la Bdd GLPI :

```bash
sudo DBPASS=$(openssl rand -hex 24)
```

Créer ensuite la Bdd de GLPI comme suit :

```bash
sudo mysql <<SQL
CREATE DATABASE IF NOT EXISTS glpi
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
CREATE USER 'glpi'@'localhost'
IDENTIFIED BY '${DBPASS}';
GRANT ALL PRIVILEGES ON glpi.*
TO 'glpi'@'localhost';
FLUSH PRIVILEGES;
SQL
```

Conserver le MDP dans un fichier accessible uniquement par _root_ :

```bash
sudo umask 077
sudo echo "$DBPASS" > /root/glpi-db-password
sudo unset DBPASS
```

Activer les fuseaux horaires dans MariaDB :

```bash
sudo mariadb-tzinfo-to-sql /usr/share/zoneinfo | sudo mariadb -u root -p mysql
```

Redémarrer MariaDB :

```bash
sudo systemctl restart mariadb
```

### Installation de GLPI

Récupérer le paquet GLPI :

```bash
cd /tmp
sudo wget https://github.com/glpi-project/glpi/releases/download/12.0.3/glpi-12.0.3.tgz
```

Ensuite décompresser celui-ci dans /var/www/ :

```bash
sudo tar -xzf glpi-12.0.3.tgz -C /var/www/
```

et appliquer les permissions suivantes :

```bash
sudo chown -R www-data /var/www/glpi/
```

Puis, créer ces 3 dossiers :

```bash
sudo mkdir -p /etc/glpi
sudo mkdir -p /var/lib/glpi/files
sudo mkdir -p /var/log/glpi
```

et effectuer les 2 copies suivantes :

```bash
sudo cp -a /var/www/glpi/config/. /etc/glpi/
sudo cp -a /var/www/glpi/files/. /var/lib/glpi/files/
```

Attribuer ces permissions aux 3 dossiers :

```bash
sudo chown -R www-data:www-data /etc/glpi
sudo chown -R www-data:www-data /var/lib/glpi
sudo chown -R www-data:www-data /var/log/glpi
```

Configurer GLPI pour utiliser les nouveaux dossiers :

```bash
sudo nano /etc/glpi/local_define.php
```

Entrer le contenu suivant :

```markdown
<?php
define('GLPI_VAR_DIR', '/var/lib/glpi/files');
define('GLPI_LOG_DIR', '/var/log/glpi');
```

```bash
sudo nano /var/www/glpi/inc/downstream.php
```

Entrer le contenu suivant :

```markdown
define('GLPI_CONFIG_DIR', '/etc/glpi/');
if (file_exists(GLPI_CONFIG_DIR . '/local_define.php')) {
 require_once GLPI_CONFIG_DIR . '/local_define.php';
}
```

Vérifier auparavant que ce dernier fichier n'existe pas déjà : s'il est fourni, le conserver et ne pas l'écraser.

### Configuration Apache

Créer l'hôte virtuel suivant :

```bash
sudo nano /etc/apache2/sites-available/glpi.conf
```

et y ajouter ce contenu :

```markdown
<VirtualHost *:80>

ServerName ip-vm-debian
 
 DocumentRoot /var/www/glpi/public
 
 <Directory /var/www/glpi/public>
 Require all granted
 
 AllowOverride None
 Options FollowSymLinks
 
 RewriteEngine On
 
 # S'assurer que les en-têtes d'autorisation sont transmis à PHP.
 # Certaines configurations d'Apache peuvent les filtrer et empêcher l'utilisation de l'API, de CalDAV, etc.
 RewriteCond %{HTTP:Authorization} ^(.+)$
 RewriteRule .* - [E=HTTP_AUTHORIZATION:%1]
 
 # Rediriger toutes les requêtes vers le routeur GLPI, sauf si le fichier existe.
 RewriteCond %{REQUEST_FILENAME} !-f
 RewriteRule ^(.*)$ index.php [QSA,L] 
 </Directory>

 <FilesMatch \.php$>
    SetHandler "proxy:unix:/run/php/php8.4-fpm.sock|fcgi://localhost/"
 </FilesMatch>
 
 ErrorLog ${APACHE_LOG_DIR}/glpi_error.log
 CustomLog ${APACHE_LOG_DIR}/glpi_access.log combined

</VirtualHost>
```

Activer ensuite le site :

```bash
sudo a2dissite 000-default.conf
sudo a2ensite glpi.conf
```

Activer les modules Apache suivants :

```bash
sudo a2enmod rewrite
sudo a2enmod proxy_fcgi
sudo a2enmod setenvif
```

Activer ce fichier de configuration Apache :

```bash
a2enconf php8.4-fpm
```

### Installation Web de GLPI

URL d'accès = `http://ip-vm-debian`

Page 1 - GLPI Installation -> Bouton Aller à la page d'installation  
Page 2 - Sélectionnez votre langue -> Français -> Bouton OK  
Page 3 - Début de l'installation -> Bouton Installer  

Page 4 - GLPI vérifie si tous les prérequis sont respectés -> Bouton Continuer

Page 5 - Configuration de la connexion à la base de données  
Serveur SQL : Entrer localhost  
Utilisateur SQL : Entrer l'utilisateur glpi ci-dessus  
Mot de passe SQL : Entrer le DBPASS ci-dessus -> Bouton Continuer  

Page 6 - Veuillez sélectionner une base de données -> Sélectionner La Bdd existante -> Bouton Continuer  
Page 7 - Initialisation de la base de données (Attendre la fin) -> Bouton Continuer  
Page 8 - Récolter des données - Décocher Envoyer "Statistique d'usage" -> Bouton Continuer

Page 9 - L'installation est terminée -> Bouton Utiliser GLPI

### Réglages divers

Neutraliser le fichier install.php puisqu'il n'est plus nécessaire :

```bash
sudo mv /var/www/glpi/install/install.php /var/www/glpi/install/install.php_save
```

**Fin.**
