Instalation de jena pour la web sémantique :   
1) aller sur http://jena.apache.org/download/index.cgi   
2) télécharger apache-jena-fuseki-2.4.1 et apache-jena-3.1.1  
3) extraire apache-jena-fuseki-2.4.1 sur le disque  
4) aller dans le dossier ou on a extrait apache-jena-fuseki-2.4.1 et lancer le fueseki-server.bat ou le fueseki-server selon l'os pour un premier lancement  
5) arrêter le serveur  
6) copier le fichier [http://imss-www.upmf-grenoble.fr/~davidjer/javaee/ALBUM.ttl](http://imss-www.upmf-grenoble.fr/~davidjer/javaee/ALBUM.ttl) dans le répertoire run/configuration de jena  
7) relancer le serveur  
8) vérifier sur [http://localhost:3030/](http://localhost:3030/) que ca marche bien  
9) pour utiliser jena dans eclipse copier tous les .jar ce trouvant dans apache-jena-3.1.1.zip/lib/ dans le dossier lib de tomecatEE 