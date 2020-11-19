# Setup

## Mise en place de l'environnement Java

Afin de pouvoir contribuer au projet vous devrez suivre ces différentes étapes afin d'avoir un environnement efficace.  
Après avoir clonée le repo, ouvrez sa racine avec l'éditeur IDEA (éditeur utilisé par l'équipe).  
Suite à cela vous devrez allez rajouter la librairie LeapJava.jar de la manière suivante: `File > Project Structures > Librairies > Add`  
Vous pouvez maintenant allez créer un exécuteur, pour cela sélectionner "Add Configuration", choisissez la classe Main en tant que classe principale et ajouter la VM Options `-Djava.library.path=${LEAP_NATIVE_LIB}`.  
A présent vous pouvez retourner dans `File > Settings > PathVariable` et rajouter **LEAP_NATIVE_LIB** pointant vers le dossier de la librairie native (Attention à bien prendre en compte le x32 ou x64 !).  
> Exemple: ~/<MyPath>/LeapSDK/lib/x64  

## Execution d'un Programme

Une fois votre LeapMotion connecté, assurez vous que le daemon est lancé (Led rouge dans le capteur quand le daemon est actif).  
Vous pouvez à présent lancer le code depuis IDEA (maj+F10) avec la configuration créé durant le point précedent
