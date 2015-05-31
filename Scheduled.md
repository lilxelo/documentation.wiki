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
