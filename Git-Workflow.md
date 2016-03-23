Es de vital importancia seguir una metodologia para trabajar correctamente con git y github, de tal forma que siempre haya trazabilidad entre las tareas y los cambios en el codigo del repositorio.

Por favor seguir estas simples reglas al momento de trabajar con este y cualquier otro repositorio.

####Comenzar a trabajar en un repositorio nuevo
Cambiarse al directorio correspondiente (`~/code` en este ejemplo, pero puede ser cualquier otro).
```
cd ~/code
```
Clonar el repositorio via SSH
```
git clone git@github.com:lextes/ShowMovie.git
```

####Resolver Issues dentro de un repositorio existente
Cambiarse al directorio del repositorio en cuestion
```
cd ~/code/ShowMovie
```
Siempre es buena idea antes de trabajar con un repositorio, actualizar el branch master a la ultima version.
```
git checkout master
git pull
```
Crear un branch cuyo nombre indique si se trata de resolver un BUG o FEATURE, seguido por un slash y el numero de issue.

Por ejemplo, suponiendo que vamos a resolver un BUG y el numero de issue es el 24, seria algo asi.
```
git checkout -b bug/24
```
Para cambiarse de branch ya existente es: git checkout feature/3 (no lleva -b).

Una vez que se hayan aplicado los cambios para resolver el bug, es necesario hacer un commit y luego un push. El comentario en el commit es importante porque servira para crear una referencia entre este y el issue que resuelve.

Puede haber mas de un commit/push para un issue y es de hecho normal. Por ejemplo, supongamos que el bug no es algo que se puede resolver en un dia, pero queremos que los avances se muestren en el repositorio por dos motivos: primero, porque nuestro codigo estara seguro ahi; segundo, porque otros podran ver el avance que se lleva sobre la resolucion del issue.

En este ejemplo, vamos a suponer que nada mas hay un commit y que este, resuelve el issue. Las instrucciones que habria que ejecutar son algo asi:
```
git add --all
git commit -m "fixes #24"
git push origin bug/24
```

####Pull Request
Una de las partes importantes en el flujo de resolver issues, es integrar nuestros cambios en el branch donde estamos trabajando, hacia el branch master.

Normalmente no somos los unicos trabajando en un repositorio, por lo que suele ser comun que nuestros cambios sean revisados por alguien mas. Esta revision puede ser que involucre mas cambios, los cuales deberan traducirse en mas commit/push hasta que sean resueltos.

En cualquier caso, siempre debe mantenerse el mismo PR vivo, hasta que se haga un merge con el branch master o bien, en caso que los cambios no lleguen ahi por cualquier motivo (mal codigo, no se requiere resolver el issue, etc), entonces el PR se cerrara, como cualquier otro issue y no debe eliminarse el branch, para conservar el historico de cambios en el repositorio.

Ahora bien, vamos a suponer un caso ideal, donde el codigo ha sido enviado al repositorio por medio de un commit/push y este cumple lo necesario para resolver el issue. Entonces alguien mas, revisara nuestros cambios y una vez que este de acuerdo con ellos, hara un merge.

En este punto, cuando se ha realizado el merge entre nuestro branch y el branch master, ha terminado el trabajo y la issue se considerara como resuelta.

####Anotaciones en comentarios y Trazabilidad
Una de las cosas mas interesantes de trabajar con la metodologia agil de desarrollo de git/github es que se puede conservar una trazabilidad entre cualquier cambio y la issue que genero dicho cambio.

Evidentemente cualquier cambio debe cumplir estas reglas basicas para poder ser trazable:

1. El nombre del branch sea identificable con el issue que se esta resolviendo

2. Al momento de hacer cualquier commit, incluir en los comentarios `#numero de issue` para que Github pueda hacer automaticamente una liga entre el commit y el issue que esta relacionado

3. Una vez que se hace un PR, este es un issue como cualquier otro y tambien tiene un numero. Hacer un comentario desde el issue original, hacia el issue del PR, creando de este modo, una trazabilidad automatica entre ambos. Por ejemplo, suponiendo que estamos resolviendo el issue #24 y el PR ha generado el issue #25, el comentario que deberiamos incluir en el issue #24 es este:
```
PR: #25
```

####Notificaciones
Github de forma automatica, genera notificaciones a todos los involucrados en un issue. Por ejemplo si el usuario Alejandro crea un issue y se la asigna al usuario Mauricio, entonces automaticamente Mauricio recibira una notificacion que tiene una nueva issue asignada.

Pero puede ser que el usuario Alejandro crea una issue que el mismo u otra persona distinta a Mauricio, resolvera. Sin embargo requiere notificar a Mauricio de algun comentario en esta issue. Entonces el usuario Alejandro deberia hacer un comentario que comienze con una arroba, seguida del nombre de usuario de Mauricio, para que entre en la cadena de notificaciones. Por ejemplo:
```
Necesito que revises estos cambios Mau @mauleyzaola
```