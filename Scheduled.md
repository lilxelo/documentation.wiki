Esta librería permite programar tareas a ejecutar mediante un patrón de tiempo. Tiene un control de estado, conociendo en todo momento todas las tareas que se han programado en *Scheduled.jobs* y pudiendo por lo tanto realizar acciones sobre éstas.

Las tareas son objetos de tipo Scheduled.

```javascript
var Scheduled = require("scheduled");

var myJob = new Scheduled({
	id: "minuteTaskEven",
	pattern: "*/2",
	task: function(){
		console.log("Minuto par");
	}
}).start();

```
##Crear una tarea
Cada tarea se crea con un conjunto de propiedades:
+ **id**: String. Identificador de la tarea.
+ **pattern**: String. Patrón de tiempo en el que se ejecutará la tarea. Sigue el [formato cron](http://www.nncron.ru/help/EN/working/cron-format.htm).
+ **task**: function. Tarea a ejecutar.

```javascript
var myJob = new Scheduled({
	id: "minuteTaskEven",
	pattern: "*/2",
	task: function(){
		console.log("Minuto par");
	}
}).start();

```

###Patrón cron-job

* * * * * *

| | | | | | 

| | | | | +-- Year              (range: 1900-3000)

| | | | +---- Day of the Week   (range: 1-7, 1 standing for Monday)

| | | +------ Month of the Year (range: 1-12)

| | +-------- Day of the Month  (range: 1-31)

| +---------- Hour              (range: 0-23)

+------------ Minute            (range: 0-59)

##Propiedades
###Scheduled.jobs
Es una propiedad estática.
Es de tipo *ObjectArray*, contiene todas las tareas que se han programado.  Cada vez que se crea un nueva tarea programada se inserta en Scheduled.jobs.

Al ser de tipo ObjectArray permite capturar mediante identificador una tarea y manipularla, entre muchas otras funcionalidades. [Ver ObjectArray](https://github.com/bifuer/ObjectArray).

###myJob.last
Última vez que se ejecutó la tarea. En caso de aún no haberse ejecutado, devolverá *undefined*.

###myJob.next
Próxima vez que se va a ejecutar la tarea. Si no se va a ejecutar más, devolverá *undefined*.

##Métodos
###Scheduled.close()
Es un método estático.
Para todas tareas programadas.

###myJob.start()
Inicia la programación de una tarea. Si no toca que se ejecute, no se ejecutará.

###myJob.stop();
Para la programación de una tarea.

###myJob.launch();
Ejecuta una tarea sin inicial su programación.

###myJob.clear();
Elimina la tarea de Scheduled.jobs.




------------------------------------

http://www.nncron.ru/help/EN/working/cron-format.htm

var Scheduled = require("scheduled");
var i18n = require("textualization");
i18n.languages = ['es'];
/*
scheduled 2min. 
cron-jobs
Cada dos minutos muestra unmensaje en consola

Scheduled.jobs es un object array que contiene todas las tareas que se han programado.
cada vez que se hace un new Scheduled se mete en Scheduled.jobs

Scheduled.close(); // hace un stop de todos los jobs.
cada job tiene las propiedades con las que se crean, tiene un método configure, para reconfigurar el job. 
metodo start. que inicia esa programación.
metodo stop. que para la programación
metodo launch, que dispara la tarea.
metodo clear. que crea el job del cron y se apaga.

cada job: 
- last  - undiefined si todavia no se ha ejecutado. la ultima vez que se ejecutó.
- next - la proxima vez que se va a ejecutar la tarea. puede ser undefined.
*/

var myJob = new Scheduled({
	id: "minuteTaskEven",
	pattern: "*/2", //patron, string, patron del tipo crojob
	task: function(){
		console.log("Minuto par");
	}//función - tarea que se va a realizar
}).start();
