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


Mise en place de TomcatEE  
Suivre le topo du prof ou si vous voulez faire compliqué, sionon :   
1) télécharger ma version de tomcatEE  [https://drive.google.com/open?id=0B_-tKMPzBqVWMFNLWGloT1E1bFE](https://drive.google.com/open?id=0B_-tKMPzBqVWMFNLWGloT1E1bFE)  
2) décompresser sur le disque à un chemin sans espace  
3) modifier le fichier conf/tomee.xml et modifier la ligne JdbcUrl jdbc:derby:C:/bdd/AlbumDB;create=true par JdbcUrl jdbc:derby:VOTRECHEMINPOURLABDD;create=true  
4) ouvrir eclipse aller sur New -> Dynamic web project  
5) cliquer sur "New Runtime", sélectionner "appacheTomcat 7",  "next" , donner un nom à votre runtime et sélectionner le dossier ou vous avez décompressé tomcatEE, puis cliquer sur terminer     
6) vous avez un onglet serveur dans l'explorateur des projets, bien vérifier que le fichier tomee.xml est présent sinon le copier depuis le dossier config du serveur   
7) faire le git clone du projet  
8) dans le web.xml modifier la partie en gras par le doissier de votre projet sur le disque, c'est pour l'enregistrement des photos, si vous ne mattez pas le dossier du projet ca ne marche pas..   
\<!-- Directoire ou sauvegarder les photos --\>  
  \<context-param\>  
    \<param-name\>directory\</param-name\>  
    \<param-value\>**C:\Users\Barna\workspace\rera\**WebContent\resources\img\</param-value\>  
  \</context-param\>  
8) en sélectionnant le fichier acceuil.xhtml et en faisant run on server ca devrait marcher... si tout se passe bien...


Pour Jena ce serait cool d'utiliser cette vocab : 
[https://jena.apache.org/documentation/javadoc/jena/org/apache/jena/vocabulary/VCARD.html](https://jena.apache.org/documentation/javadoc/jena/org/apache/jena/vocabulary/VCARD.html)
