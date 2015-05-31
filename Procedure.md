http://jsfiddle.net/lilxelo/8sqc5r0L/

La **clase Procedure** permite trabajar con tareas que deben resolverse de forma **secuencial** o **paralela** de una forma controlada, con obtención de resultados y errores.

**Ejecución de tareas de forma secuencial**
```javascript
var Procedure = require("procedure");

//Creación del procedimiento
var myProcedure = new Procedure();

//Adición de 3 tareas
myProcedure.add(function(done){console.log("Tarea A");done();});
myProcedure.add(function(done){console.log("Tarea B");done();});
myProcedure.add(function(done){console.log("Tarea C");done();});

//Empaquetado de tareas de forma secuencial
myProcedure.queue();

//Lanzamiento de las tareas de forma secuencial y obtención de errores
myProcedure.launch(function(errors){
    if (errors){
        console.log("Finalizado con ERRORES", arguments);
    }else{
        console.log("Finalizado correctamente", arguments);
    }
});
```

**Ejecución de tareas de forma paralela**
```javascript
var Procedure = require("procedure");

var myProcedure = new Procedure();

myProcedure.add(function(done){console.log("Tarea 2A");done();});
myProcedure.add(function(done){console.log("Tarea 2B");done();});
myProcedure.add(function(done){console.log("Tarea 2C");done();});

//Empaquetado de tareas de forma paralela
myProcedure.race();

myProcedure.launch(function(errors){
    if (errors){
        console.log("Finalizado con ERRORES", arguments);
    }else{
        console.log("Finalizado correctamente", arguments);
    }
});

```

###Race
Lanzar n tareas de forma asíncrona, de forma que en el momento que las n tareas finalicen, obtendremos el conjunto de resultados.

###Lanzar tareas de forma secuencial.

function launcher(context,name,func,args){
  var catcher = context.done.bind(context,name);
  catcher.result = catcher.bind(context,undefined);
  setTimeout(function(){
       try {
        func.apply(context,args.concat([catcher]));
      } catch (error) {
        error.message = "Procedure error in '"+name+"' > "+error.name+" "+error.message;
        error.name = "ProcedureError";
        catcher(error);
      }  
  }, Math.round(Math.random()*100));  
}

var myProcedure = new Procedure();
myProcedure.add("Job1",function(done){console.log("Tarea A");done();});
myProcedure.add(function(done){console.log("Tarea B");done();});
myProcedure.add(function(done){console.log("Tarea C");done();});

myProcedure.queue(); //agrupar todas las tareas añadidas HASTA EL momento para su ejecución en paralelo.

myProcedure.add("Job1",function(done){console.log("Tarea 2A");done(undefined,24,25,26,27);});
myProcedure.add("Job2",function(done){console.log("Tarea 2B");done.result(24);});
myProcedure.add("Job3",function(done){console.log("Tarea 2C");done();});

myProcedure.race();

myProcedure.add(function(result,done){console.log("result-race: ",result);console.log("Tarea 3A");done.result(15);});
myProcedure.add(function(result,done){console.log("Tarea 3B");done();});
myProcedure.add(function(done){console.log("Tarea 3C");done.result(1);});

myProcedure.queue();

myProcedure.add(function(result,done){console.log("Tarea 4A");done();});
myProcedure.add(function(done){console.log("Tarea 4B");done();});
myProcedure.add(function(done){console.log("Tarea 4C");done();});

myProcedure.queue();

myProcedure.launch(function(errors){
    if (errors){
        console.log("Finalizado con ERRORES", arguments);
    }else{
        console.log("Finalizado correctamente", arguments);
    }
});

---------------------------------------------

var Procedure = require("procedure");

/*
para ejecutar de forma ordenada, o paralela
para trabajar con tareras asincronas que deben de resolverse ya sea de forma secuencial o paralela. 

queue()> 
race()>


*/



var myProcedure = new Procedure();
//Al añadir las tareas de esta forma se ejecutarán secuencialmente: 
myProcedure.add(function(done){console.log("Tarea A");done();});
myProcedure.add(function(done){console.log("Tarea B");done();});
myProcedure.add(function(done){console.log("Tarea C");done();});

/*
//Con este método lanza el procedimiento y necesita una función de control que se dispará al finalizar el msimo, ya sea con errores o no. 
myProcedure.launch(function(errors){
    if (errors){
        console.log("Finalizado con ERRORES", arguments);
    }else{
        console.log("Finalizado correctamente", arguments);
    }
});

// cualquier tarea ejecutada deantro de un procedimiento recibe como primer parámetro una referencia a la siguiente tarea a realizar: "done". O dicho de otra forma recibe un controlador para finalizar la tarea o informar de un error mediante done.result() y pasando un error.
*/

myProcedure.race(); //agrupar todas las tareas añadidas HASTA EL momento para su ejecución en paralelo.

myProcedure.add(function(done){console.log("Tarea 2A");done();});
myProcedure.add(function(done){console.log("Tarea 2B");done();});
myProcedure.add(function(done){console.log("Tarea 2C");done();});

myProcedure.race();

myProcedure.add(function(done){console.log("Tarea 3A");done();});
myProcedure.add(function(done){console.log("Tarea 3B");done();});
myProcedure.add(function(done){console.log("Tarea 3C");done();});

myProcedure.queue();

myProcedure.add(function(done){
	console.log("Tarea 4A");
	setTimeout(done, Math.round(Math.random()*100));
});
myProcedure.add(function(done){console.log("Tarea 4B");done();});
myProcedure.add(function(done){console.log("Tarea 4C");done();});

myProcedure.race();

myProcedure.launch();


// El conjunto de un race devuelve siempre un array, que es el resultado de cada una de las tareas, si existe. 
// El array llega con el nombre de las tareas, si le pusiste nombre.

/*
Para que la tarea devuelva un resultado se: 
		- done(undefined,24);
		- done.result(24);

El undefined es para los errores.
*/
/*
Si varias tareas dentro de un queue devuelven parámetros que queremos tener para la siguiente tarea, hace un done.result, 
y la siguiente tarea tendrá que tener en el function(result,done)


*/

