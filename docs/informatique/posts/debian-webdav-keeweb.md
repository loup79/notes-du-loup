---
title: Debian - WebDAV et KeeWeb
summary: Gestionnaire de mots de passe KeeWeb.
authors: 
  - G.Leloup
date: 2025-12-06
categories: 
  - Debian
---

## Préparation WebDAV

Créer un dossier webdav :

```bash
sudo mkdir /var/www/html/webdav
```

Déclarer son propriétaire et les permissions :

```bash
sudo chown -R www-data:www-data /var/www/html/webdav
sudo chmod 700 /var/www/html/webdav
```

Activer les modules Apache nécessaires à WebDAV :

```bash
sudo a2enmod dav
sudo a2enmod dav_fs
sudo a2enmod headers
sudo a2enmod rewrite
```

Redémarrer le serveur Apache :

```bash
sudo systemctl restart apache2
```

### Configuration

Editer le fichier d'hôte virtuel xxx.conf :

```bash
nano /etc/apache2/sites-available/xxx.conf
```

<!-- more -->

Ajouter sous la ligne CustomLog... :

```markdown
# WebDAV - Instructions
DavLockDB "/var/lock/apache2/DavLock"

Alias /webdav /var/www/html/webdav
<location /webdav>
   DAV On

   Options Indexes
</location>
```

**Alias** mappe les URL `https://nom-de-domaine/webdav` vers le dossier /var/www/html/webdav/.

**DAV On** indique à Apache d’activer WebDAV pour le dossier /var/www/html/webdav/.

**Options Indexes** permet de lister le contenu du dossier webdav.

Redémarrer le serveur Apache :

```bash
sudo systemctl restart apache2
```

WebDAV fonctionne sans authentification.  
Accès autorisé en lecture seule.

Pour le tester, créer un fichier texte :

```bash
echo "Fichier texte présent dans dossier webdav pour test" | sudo tee -a /var/www/html/webdav/webdav.txt
```

et se connecter :

`https://nom-de-domaine/webdav`

Le fichier doit être listé et téléchargeable.

### Authentification

Exemple pour un site HTTP situé derrière un reverse proxy sécurisé HTTPS.

Créer un fichier caché .htpasswd :

```bash
sudo htpasswd -c /etc/apache2/.htpasswd nom-utilisateur
sudo chown root:www-data /etc/apache2/.htpasswd
sudo chmod 640 /etc/apache2/.htpasswd
```

Un MDP sera demandé pour l'utilisateur nom-utilisateur.

Editer de nouveau le fichier d'hôte virtuel xxx.conf :

```bash
nano /etc/apache2/sites-available/xxx.conf
```

Ajouter dans la section &lt;Location /webdav&gt; :

```markdown
    AuthName "Zone interdite"
    AuthType "Basic"
    AuthBasicProvider file
    AuthUserFile "/etc/apache2/.htpasswd"
    Require valid-user
```

et commenter la ligne :

```markdown
Options Indexes
```

Redémarrer Apache :

```bash
sudo systemctl restart apache2
```

et effectuer une connexion :

`https://nom-de-domaine/webdav`

Une fenêtre de sécurité s'ouvre :  
Entrer nom-utilisateur + MDP du fichier .htpasswd.

La page Web ouverte doit afficher :  
_Forbidden_  
_You don't have permission to access this resource._

## Keepass

![keepass.jpg, avr. 2020](../images/2026/12/keepass.jpg)

## Keeweb

Créer un fichier config.json dans le dossier DocumentRoot :

```bash
sudo nano /var/www/html/config.json
```

et entrer le contenu suivant :

```markdown
{
  "settings": {
        "theme": "wh",
        "locale": "fr-FR",
        "idleMinutes": 10,
        "webdav": true,
        "webdavSaveMethod": "put",
        "dropbox": false,
        "gdrive": false,
        "onedrive": false,
        "canOpenDemo": false,
        "autoSave": true,
        "colorfullIcons": true
     },
  "files": [
    {
      "storage": "webdav",
      "name": "nom-bdd-keepass",
      "path": "/webdav/nom-bdd-keepass.kdbx",
      "options": { "user": "nom-utilisateur", "password": "mot-de-passe" }
    }
  ]
}
```

Le _mot-de-passe_ est celui utilisé lors de la création du fichier _.htpasswd_.

Ajouter ensuite dans l'hôte virtuel xxx.conf :  
\- Sous la section Location

```markdown
# Keeweb - Instructions
RewriteEngine on
RewriteCond %{REQUEST_METHOD} OPTIONS
RewriteRule ^(.*)$ blank.html [R=200,L,E=HTTP_ORIGIN:%{HTTP:ORIGIN}]

# Si Apache situé derrière un Reverse Proxy et HTTPS géré par le Reverse Proxy
RequestHeader edit Destination ^https: http: early

# Redirection vers son fichier de configuration
RedirectMatch 301 ^/$ /keeweb/?config=/config.json
```

\- Dans la section Location sous #Options Indexes

```markdown
# Recommandé par Keeweb, partage des ressources entre origines multiples CORS
# Lié au reverse proxy utilisé sur le NAS Synology
Header always set Access-Control-Allow-Origin "nom-de-domaine"
Header always set Access-Control-Allow-Headers "origin, content-type, cache-control, accept, authorization, if-match, destination, overwrite"
Header always set Access-Control-Expose-Headers "ETag"
Header always set Access-Control-Allow-Methods "GET, HEAD, POST, PUT, OPTIONS, MOVE, DELETE, COPY, LOCK, UNLOCK"
Header always set Access-Control-Allow-Credentials "true"
```

Redémarrer Apache :

```bash
sudo systemctl restart apache2
```

**Fin.**
