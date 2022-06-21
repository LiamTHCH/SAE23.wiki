# Déploiement Django
Nous allons déployer Django sur un serveur de production sur debian 11 avec ngnix et progresql

Etapes:
		* 	installation des prerequis
		* Mise en place de la base de données 
		* Téléchargement du projet 
		* Configuration du python 
		* Mise en place du service
		* Configuration de NGIX
		* Connecter la BDD avec Django
		* Injecter des données préenregistrées
		* Explications Configuration Django

## Installation prérequis
```
apt install python-pip python-dev libpq-dev postgresql postgresql-contrib nginx curl git
```


## Mise en place de la BDD
Pour ce connecter :
```
sudo -u postgres psql
```
Puis crée la BDD:
```
CREATE DATABASE myproject;
```
Puis crée un utilisateur :
```
CREATE USER toto WITH PASSWORD 'toto';
```
Puis ajouter des rôles a notre utilisateur:
```
ALTER ROLE toto SET client_encoding TO 'utf8';
ALTER ROLE toto SET default_transaction_isolation TO 'read committed';
ALTER ROLE toto SET timezone TO 'UTC';
```
Puis autoriser notre utilisateur à utiliser la BDD:
```
GRANT ALL PRIVILEGES ON DATABASE myproject TO toto;
```
Puis on peut sortir de la BDD:
```
\q
```

## Téléchargement du Projet 
Pour télécharger le projet et les fichiers nécessaires à la configuration du server:
```
git clone https://github.com/LiamTHCH/SAE23.git
```
Aller dans le dossier du projet:
```
cd SAE23
```

## Configuration du python
Installer les paquets python:
```
pip install -r DriveProject/requirements.txt
```

## Mise en place du service
Se mettre en root:
```
sudo su
```

Changer les Paths ( localisation du dossier git , dans notre cas _home_debian_myprojectdir_)
```
[Unit] 

Description=gunicorn daemon 

Requires=gunicorn.socket 

After=network.target 

[Service] 

User=root

Group=www-data 

WorkingDirectory=/home/debian/myprojectdir/SAE23/DriveProject 

ExecStart=/home/debian/myprojectdir/SAE23/DriveProject/run.sh 

[Install]

WantedBy=multi-user.target
```

Puis copier les deux fichier de configuration:
```
cp Config_server/gunicorn.service /etc/systemd/system/gunicorn.service

cp Config_server/gunicorn.socket /etc/systemd/system/gunicorn.socket

```

Puis démarrer ses services :
```
sudo systemctl start gunicorn.socket
sudo systemctl enable gunicorn.socket

sudo systemctl daemon-reload
sudo systemctl restart gunicorn
sudo systemctl enable gunicorn
```

Puis pour voir si ils fonctionnent :
```
sudo systemctl status gunicorn
sudo systemctl status gunicorn.socket
```

Si jamais il y a une erreur (sûrement une erreur sur la location du fichier run.sh):
```
sudo journalctl -u gunicorn.socket
sudo journalctl -u gunicorn
```

## Configuration NGIX
Récupérer l’adresse IP du server:
```
Hostname -I
```

Modifier le fichier `Config_Server/myproject` pour changer l’adresse IP du server (dans notre cas 10.0.1.119):
```
server {
   listen 80; 
   server_name 10.0.1.119;
 
   location = /favicon.ico { access_log off; log_not_found off; }
   location /static/  {
       root /home/debian/myprojectdir/SAE23/DriveProject;	
   }


   location / {
       include proxy_params;
       proxy_pass http://unix:/run/gunicorn.sock;
   }

}
```

Puis copier le fichier dans `/etc/nginx/sites-available/myproject` avec la commande:
```
cp Config_Server/myproject /etc/nginx/sites-available/myproject
```

Puis activer le fichier :
```
sudo ln -s /etc/nginx/sites-available/myproject /etc/nginx/sites-enabled
```

Puis tester la configuration :
```
sudo nginx -t
```

 Puis redémarrer NGIX:
```
sudo systemctl restart nginx
```

Pour voir les logs:
```
sudo tail -F /var/log/nginx/error.log
```


## Connecter la BDD avec Django
La configuration à déjà été mis en place dans les paramètres du projet (explications plus loins)
Pour crée les tables, on peut utiliser django :
```
python3 DriveProject/manage.py makemigrations
python3 DriveProject/manage.py migrate
```

Ou alors les commandes sont dans le fichier `DriveProject/sql.pgsql`

## Injecter des données préenregistrées 
Il y a des données préenregistrées dans le fichier `DriveProject/init.json`
Pour les injecter dans django :
```
python3 manage.py loaddata DriveProject/init.json
```

Ou alors le faire en SQL avec le fichier `DriveProject/init.pgsql`
Avec la commandes suivante:
```
psql myproject < DriveProject/init.pgsql
```


## Explications Configuration Django
Pour passer en mode de production il faut changer ces lignes:
```
ALLOWED_HOSTS = ['*','https://drive.liamtc.tech','10.0.1.148']
```
 Il faut ajouter le nom de domaine et l’IP

Puis si on utilise le SSL, il faut ajouter cette ligne:
```
CSRF_TRUSTED_ORIGINS = ['https://*.liamtc.tech','https://*.127.0.0.1']
```
Il faut ajouter le nom de domaine en https






