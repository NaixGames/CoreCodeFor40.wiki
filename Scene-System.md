Aca explico como funciona el sistema de escenas de las librerias de Godot. La idea de este sistema es permitir flexibilizar poder ejecutar escenas en el editor y luego hacer transcisiones de forma eficiente. Esto incluye poder evitar cargar dos veces sistemas comunes, como UI, objetos comunes, archivos de audio, etc.

Para permitir esto hago la separacion de un escena en elementos no permenantes (NPE), elementos permanentes (PE) y una escena completa. Esto se ve asi:

![image](https://github.com/NaixGames/CoreCodeFor40/assets/91845220/ededee23-6c2a-4fab-8dd6-bec4ea2e2d8d)

Los elementos no permanentes son una escena diferente guardada en memoria de forma separada. Esto permite descargar una parte no permanente de una escena y cargar otra, manteniendo todos los otros elementos (que denuevo, suele incluir musiva, UI, objetos comunes entre ambas; como el jugador). 

Para crear una escena con este formato, hay un docker que simplifica el trabajo:

![image](https://github.com/NaixGames/CoreCodeFor40/assets/91845220/e44772ff-6e1a-4873-8d1c-2190f13b6662)

Para crear la escena solo basta darle el path donde guardarla, el nombre y si es 2D o 3D (notese que lo ultimo es importante no para la escena en si, si no para el object pooler).

Para poder llamar una transicion de escena en un script basta usar SceneTransitionManager.Instance.HeavyTransitionToNewScene(sceneName) (con sceneName el nombre de la escena) para hacer una transicion que descarta todos los elementos y SceneTransitionManager.Instance.LightTransitionToNewScene(sceneName) para una transicion que solo cambia los elementos no permanentes. Para que esto suceda con exito la scene tiene que estar registrada en la SceneDatabase. Este recurso se ve mas o menos asi:

![image](https://github.com/NaixGames/CoreCodeFor40/assets/91845220/18fd0c3a-10d9-4ec8-ac75-07e3d92517cf)

Lo importante es el primer campo de SceneToUIDMapping. Ahi es donde hay que agregar un elemento que tengas strings en la llave y en el valor. La llave debe ser el nombre tu escena. Y el valor debe ser el UID (que se consigue haciendole segundo click en el inspector y haciendo click en copy UID):

![image](https://github.com/NaixGames/CoreCodeFor40/assets/91845220/a6385103-942d-455f-b1ae-5d1f4496b264)

Una vez pegados ambos nombres en el diccionaria recordar apretar "agregar key" luego en el SceneDatabase apretar "Update scene database mappings". Notar que dado que el scenedatabase guarda los UID, si alguna escena es movida en el proyecto, solo basta borrar los diccionarios inferiores y volver a apretar "Update scene database mappings".