![logo](http://www.haut-rhin.fr/templates/cg68/images/logo_cg68.jpg) 

# Procédure d'installation

Document support :
 * https://github.com/Esri/geoportal-server/wiki/Installation-Version-1.2.5#Windows
 * https://github.com/Esri/geoportal-server/wiki/How-to-Set-Up-an-Esri-Geoportal-Server-on-Linux


####Etape 1 : installation de tomcat (cf. installation par la DSI)
####Etape 2 : clonage du dépôt à l'adresse : https://github.com/infogeo68/geoportal_1.2.5.git
####Etape 3 : copier l'ensemble des dossiers "catalog" et "WEB-INF" en écrasant le dossier déployer par le .war<

L'ensemble des fichiers contenus dans ce dépôt sont soit des nouveaux fichiers soit des fichiers qui écrasent les existants. Dans ce dernier cas, ils modifient quelques paramètres à l'intérieur du fichier.

Les fichiers importants : 

1. le fichier de configuration : tomcat/webapps/geoportal/WEB-INF/classes/gpt/config/gpt.xml : il contient les paramètres 
 

