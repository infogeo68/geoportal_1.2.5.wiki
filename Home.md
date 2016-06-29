![logo](http://www.haut-rhin.fr/templates/cg68/images/logo_cg68.jpg) 

# Procédure d'installation

Document support :
 * https://github.com/Esri/geoportal-server/wiki/Installation-Version-1.2.5#Windows
 * https://github.com/Esri/geoportal-server/wiki/How-to-Set-Up-an-Esri-Geoportal-Server-on-Linux

>Avertissement : les logins et les mots de passe ont été effacés dans le fichier de configuration

####Etape 1
Installation de tomcat (cf. installation par la DSI)

####Etape 2
Clonage du dépôt à l'adresse : https://github.com/infogeo68/geoportal_1.2.5.git

####Etape 3
Copier l'ensemble des dossiers "catalog" et "WEB-INF" en écrasant le dossier déployer par le .war

L'ensemble des fichiers contenus dans ce dépôt sont soit des nouveaux fichiers soit des fichiers qui écrasent les existants. Dans ce dernier cas, ils modifient quelques paramètres à l'intérieur du fichier.


####Les fichiers importants : 

1. le fichier de configuration : "tomcat/webapps/geoportal/WEB-INF/classes/gpt/config/gpt.xml" : il contient les paramètres de connexions, les paramètres principaux de configuration de l'application.
2. le dossier "tomcat/webapps/geoportal/skins" est relatif à l'apparence du site.
3. le dossier "tomcat/webapps/geoportal/WEB-INF/classes/gpt/metadata" contient des éléments de profil (CIGAL).
4. le dossier "tomcat/webapps/geoportal/WEB-INF/classes/gpt/gxe" contient les éléments de l'interface de saisie.
 

# PS :
A noter également l'importance dans la configuration de Tomcat du ficher : 
tomcat/conf/Catalina/localhost/geoportal.xml