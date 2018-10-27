# Voici les tips pour les LD : 

## Tourelles :
* Les tourelles tirent devant elles, peut importe leur sens ;
* L'instance variable "ShootTimer" doit être changer pour créer des patterns - voir le niveau démo ;
* Si jamais la tourelle ne tire pas ou dans la mauvaise direction, changez cette valeur ;
* L'instance variable "AmmoType" vous permet de demander à tirer des "fireball" ou des "arrow" (une fois que j'aurais les flèches) ;


## Portes & levier : 
* Les portes DOIVENT avoir leur instance variable "IsTriggerActive" numéroté d'après quel porte il s'agît depuis le début du jeu - la toute première du jeu a le numéro 1, la deuxième du même niveau le numéro 2 et la porte suivante au niveau suivant a le numéro 3 - C'est OBLIGATOIRE car chaque porte doit avoir un numéro différent ! ;
* Les portes nécessites qu'un levier soit activé pour s'ouvrir - il faut donc que le levier a son instance variable "NumeroPorte" au même chiffre que la porte qu'il ouvre ;


## Piques : 
* Le joueur peut surfer dessus tant qu'il maintient une vitesse / direction, pas nécessaire d'avoir des escaliers avant ;


## Escaliers : 
* Le joueur surf toujours vers le bas ;
* Le joueur va repousser les ennemies qu'il rencontre en chemin lors du surf ;


## Ennemies : 
### Les archers : 
* Ils se tournent toujours pour être dans la direction (axe X) du joueur ;
* Ils tirent toujours devant eux ;


### Les gobelins : 
* Ils sont stupides et se suicident ;