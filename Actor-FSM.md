Aca explico a grandes rasgos como funciona el sistema de FSM.

Una Finite State Machine (O maquina de estados o FSM para acortar) es un patron de programacion para simplificar la administracion de distintos "estados" de un objeto. Por estado en general se entienda una configuracion en que el objeto se comporta de manera especifica. En videojuegos estados suelen ser correr, saltar, atacar, etc. 

Para una introduccion a las ideas y programacion detras de este patron, ver [aca](https://naixgames.github.io/tutorials/005Tutorial/), [aca](https://naixgames.github.io/tutorials/007Tutorial/) o [aca](https://gameprogrammingpatterns.com/state.html).

Para crear un nuevo actor que ocupe una maquina de estado e incluido un docker que automatiza el proceso:

![image](https://github.com/NaixGames/CoreCodeFor40/assets/91845220/fe4e6f10-4432-427f-ad16-b9056b64be21)

A esto hay que pasarle un path donde guardar el actor (en general la carpeta que contiene sus archivos correspondientes), darle el nombre del actor
 y decir si es un actor que se mueve en 2D, 3D o si es una AI para manejar otros actores. Una vez hecho, solo hay que apretar CreateFSM y el programa debera crear todos los elementos necesarios por si mismos. La base de un Actor con FSM en 3D se ve asi:

![image](https://github.com/NaixGames/CoreCodeFor40/assets/91845220/2d30fdf0-8030-4ec8-b8e9-773e56a7cecc)

Donde el primer elemento es un CharacterBody3D que tiene un script para manejar references y el segundo es un nodo que tiene un StateMachineActor script. Este ultimo es el que maneja los estados. Mas importante son los scripts y elementos creados, que se ven asi:

![image](https://github.com/NaixGames/CoreCodeFor40/assets/91845220/5305fd05-532b-4906-8595-360cab0b7867)

Son relevantes la carpeta States and y el script que termina en StateManager. Este ultimo guarda y permite usar todos los estados que queremos.
Este script se ve a grandes rasgos asi:

![image](https://github.com/NaixGames/CoreCodeFor40/assets/91845220/aa0ebed9-418d-44fd-af81-fe43e89ee3dc)

En general para agregar nuevos estados a la maquina de estados, basta crear el script correspondiente en la carpeta States y luego agregarlo
como campo en el state manager y luego inizializarlo en InitializeStates de la misma forma que se hace el estado inicial. Cada estado se ve como sigue:

![image](https://github.com/NaixGames/CoreCodeFor40/assets/91845220/580ba9f9-cec2-4884-b8aa-c649039ceb96)

InitializeStateParams es para inicializar el estado y obtener cualquier variable que se quiera. El StateMachineActor tiene un diccionario (llamado blackboard) al cual se puede acceder para obtener variables o referencias a otros nodos. ProcessAction y ProcessPhysicsAction son para las acciones y el actor realizara en este estado en Update y FixedUpdate correspondientemente. Notar que estos estados requieren devolver un estado; devolver un estado distinto al actual corresponde a una transicion de estado (ergo, cambiar un estado por otro). Para hacer esto un estado puede acceder a su StateManager usando mStateManagerCache, casteandolo a su propio tipo y luego devolviendo un estado que haya ahi.


Los estados tambien pueden reaccionar a eventos o señales externas usando QueueDelegatedEvent y OnUnqueuedDelegatedEvent. El primero metodo (que esta disponible para todos los estados) guarda un string para codificar el evento en el estado actual, y ademas (opcionalmente) guarda un diccionario en el MemoryBlackboard del FSM llamado Payload (que puede usarse para guardar agumentos de señales u otros objetos que ocacioron el event). Luego OnUnqueueDelegatedEvent se puede overridear en cada estado para decidir como reaccionan a un evento. Recordar que se puede entonces leer variables accediendo al Payload que guardamos.


Ademas como fue dicho anteriormente uno puede hacer AI que sean maquinas de estado. Esto es util pues separa la capa de actores con la capa de input. Para hacer esto solo basta elegir AI en la opcion de creacion de maquina de estado. Luego el nodo que fue creado para ser AI hay que dejarlo de hijo de la FSM del actor y ponerle en el campo de input del FSM.

TODO: Como conectar un actor con un Actor AI.