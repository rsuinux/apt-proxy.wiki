**Sorry, this wiki is in french. My english is verry poor.**
Bienvenue sur le wiki de mon docker pour apt-cacher-ng.
Celui ci est constitué de plusieurs éléments:
* Dockerfile : il constitue le cœur de mon proxy apt. Il est monté à partir d'une Debian stable. 
* docker-compose.yml: il ordonnance tout le bazar et exécute le tout.
* entrypoint.sh: le script qui est le point d'entrée permettant de finir le paramétrage du container, et de lancer le daemon.
