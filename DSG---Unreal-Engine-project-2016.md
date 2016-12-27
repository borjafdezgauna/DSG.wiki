#Team state

Para obtener información del team se puede usar ((TDPlayerController)getPlayerController())getMyBase/getEnemyBase(), que nos devuelve un unitCreationBase, donde están los atributos Health y Money de cada team


#Añadir mapas

##Target points

Hay que añadir tres target points, cada uno con un tag (Actor/tags) diferente: "StartTeam1", "StartTeam2", "StartSpectator"

##Puntos creación torres

Añadir el blueprint y asignarle un teamId (1 o 2) para saber quién es el dueño

##Inicialización cámara

En el blueprint del level hay que añadir: [link](https://drive.google.com/file/d/0B0sE00smSYOkbzVTMEVjYnNBbXc/view?usp=sharing)