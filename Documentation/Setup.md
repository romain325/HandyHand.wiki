# Setup

## Mise en place de l'environnement Java

**<!>Sans Gradle<!>**
>Afin de pouvoir contribuer au projet vous devrez suivre ces différentes étapes afin d'avoir un environnement efficace.  
Après avoir clonée le repo, ouvrez sa racine avec l'éditeur IDEA (éditeur utilisé par l'équipe).  
Suite à cela vous devrez allez rajouter la librairie LeapJava.jar de la manière suivante: `File > Project Structures > Librairies > Add`  
Vous pouvez maintenant allez créer un exécuteur, pour cela sélectionner "Add Configuration", choisissez la classe Main en tant que classe principale et ajouter la VM Options `-Djava.library.path=${LEAP_NATIVE_LIB}`.  
A présent vous pouvez retourner dans `File > Settings > PathVariable` et rajouter **LEAP_NATIVE_LIB** pointant vers le dossier de la librairie native (Attention à bien prendre en compte le x32 ou x64 !).  
> Exemple: ~/<MyPath>/LeapSDK/lib/x64  

**<!>Avec Gradle<!>**
Pour utiliser GRADLE, il vous suffira de cliquer sur le menu déroulant et double cliqué sur Application > Run, par la suite le programme se lancera, vous le verrait dans les recommendations. Conseil: Sauvegarder en tant que Confiuguration.