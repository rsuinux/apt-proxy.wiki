**Sorry, this wiki is in french. My english is verry poor.**

Bienvenue sur le wiki de mon docker pour apt-cacher-ng.
Celui ci est constitué de plusieurs éléments:
* Dockerfile : il constitue le cœur de mon proxy apt. Il est monté à partir d'une Debian stable. 
* docker-compose.yml: il ordonnance tout le bazar et exécute le tout.
* entrypoint.sh: le script qui est le point d'entrée permettant de finir le paramétrage du container, et de lancer le daemon.

Le Readme.md de la page Code vous donne la marche à suivre pour utiliser mon apt-proxy.
Il est créé de façon à garder sur la machine hôte, la visualisation:
* des logs => /var/log/apt-cacher-ng/*
* les fichiers téléchargés => /var/cache/apt-cacher-ng/*

Le script entrypoint.sh permet de régler les parametres des divers répertoires dans le containers, pas sur la machien hôte. Il faut le faire en amont.