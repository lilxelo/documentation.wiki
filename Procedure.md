http://jsfiddle.net/lilxelo/8sqc5r0L/

La **clase Procedure** permite trabajar con tareas, programando éstas para su ejecución **secuencial** o **paralela**, de una forma controlada, con obtención de resultados y errores.

###Ejecución de tareas de forma secuencial

La ejecución de tareas de forma secuencial se realiza mediante una **cola** (queue). 

Primero se agregan mediante `.add()` tareas al procedimiento, y posteriormente se **empaquetan** en una **cola** con `.queue()`.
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

//Lanzamiento de las tareas y obtención de errores
myProcedure.launch(function(errors){
    if (errors){
        console.log("Finalizado con ERRORES", arguments);
    }else{
        console.log("Finalizado correctamente", arguments);
    }
});
```

###Ejecución de tareas de forma paralela

Igualmente se añaden tareas al procedimiento mediante `.add()`. Posteriormente se **empaquetan** de forma **paralela** mediante `.race()`. 

El empaquetado es simplemente la creación de un conjunto de tareas que se ejecutarán de una forma determinada, al empaquetar nunca se ejecutan las tareas. Las tareas serán ejecutadas siempre cuando se lance el método `.launch()`.

```javascript
var Procedure = require("procedure");

var myProcedure = new Procedure();

myProcedure.add(function(done){console.log("Tarea 2A");done();});
myProcedure.add(function(done){console.log("Tarea 2B");done();});
myProcedure.add(function(done){console.log("Tarea 2C");done();});

//Empaquetado de tareas de forma paralela
myProcedure.race();

//Lanzamiento de tareas
myProcedure.launch(function(errors){
    if (errors){
        console.log("Finalizado con ERRORES", arguments);
    }else{
        console.log("Finalizado correctamente", arguments);
    }
});

```

###Ejecución secuencial y paralela

Es posible añadir tareas a un procedimiento, empaquetarlas mediante `.race()` y posteriormente seguir añadiendo tareas y empaquetarlas mediante `.queue()`. Esto creará un **primer paquete** para que las tareas que contiene sean ejecutadas de forma paralela o simultánea, y un **segundo paquete**, **que se ejecutará a la finalización del primero**, y las tareas contenidas en éste se ejecutarán de forma paralela. 

Finalmente el método `.launch()` recibe un Array con los resultados de la ejecución de las tareas.

##Empaquetados de tareas en los Procedimientos
Como ya hemos visto, para definir la forma en la que queremos que se ejecuten un conjunto de tareas utilizamos los métodos `.queue()`, para empaquetar de forma secuencial, y `.race()` para empaquetar de forma paralela. 

Hay que tener en cuenta que **es posible crear multitud de paquetes en un mismo procedimiento**. Los paquetes se ejecutarán en orden de declaración, independientemente de su empaquetado, y podrán pasar parámetros al siguiente paquete a ejecutar, dependiendo de la tipología del mismo (race o queue):
+ Si la última tarea de un paquete `.queue()` devuelve un resultado `done.result(resultado)` y la siguiente tarea a ejecutar es conocida, es decir, es una tarea independiente o es una tarea en un `.queue()`, ésta recibirá por parámetro el resultado: 

```javascript
//...
myProcedure.add(function(result,done){done.result(15);});
myProcedure.add(function(result,done){done();});
myProcedure.add(function(done){done.result(1);});

myProcedure.queue();

myProcedure.add(function(result,done){console.log(result);done();});
//....
```
+ Hay que tener en cuenta que en un conjunto de tareas empaquetadas mediante `.race()`, nunca sabremos cuál es, ni la primera tarea en ejecutarse ni la última, por lo tanto, nunca ninguna tarea de un paquete de esta tipología recibirá por parámetro ningún resultado. No obstante, un paquete `.race()` enviará al siguiente paquete (en el caso de que sea un paquete `.queue()`), o tarea conocida, un Array de resultados que contendrá los resultados de todas las tareas contenidas en el `.race()`. Ver (ejemplo JSFIDDLE)[http://jsfiddle.net/lilxelo/8sqc5r0L/]

+ 

##Métodos
###myProcedure.add( [*taskName*] , *task*, [*taskParams*] );
Este método permite añadir tareas al procedimiento. Las tareas se añaden, pero no se lanzan.
+ *taskName*: Opcional. **String** nombre de la tarea.
+ *task*: tarea o función que se añade al procedimiento. Cualquier tarea ejecutada dentro de un procedimiento recibe un controlador para finalizar la tarea: **done();**. Este controlador posibilita informar de un error y/o pasar parámetros al siguiente task en orden de ejecución si fuera necesario. 
+ *taskParams*: Opcional. Parámetros con los que será llamado el task.

**Creación de task con nombre**
```javascript
myProcedure.add("Job-1",function(done){console.log("Tarea 1");done();});
```

**Finalización con error**
```javascript
myProcedure.add(function(done){console.log("Tarea 2");done(new Error());});
```

**Finalización enviando parámetros**
```javascript
myProcedure.add(function(done){console.log("Tarea 3");done.result("OK");});
//Recogida de los parámetros mediante result
myProcedure.add(function(result,done){console.log("Tarea 1");done();});
```

**Adicción de tarea indicando los parámetros que se le pasarán cuando sea su turno de ejecución**
```javascript
myProcedure.add("Job-1",function(x,done){console.log("Tarea: "+x);done();}, x++; );
```

###myProcedure.queue()
Empaqueta las tareas para su ejecución de forma secuencial. Permite que de tarea a tarea se pasen parámetros mediante *done.result()*, recibiendo la siguiente tarea por parámetro estos valores.
```javascript
myProcedure.add(function(done){console.log("Tarea 3");done.result("OK");});
//Recogida de los parámetros mediante result
myProcedure.add(function(result,done){console.log("Tarea 1");done();});

myProcedure.queue();
```

La recogida de resultados de la ejecución de la tarea anterior se podrá realizar sólo cuando el orden de ejecución sea secuencial.


###myProcedure.race()
Empaqueta las tareas no empaquetadas aún para que se ejecuten de forma paralela. En el momento que finalicen todas las tareas del race, se obtiene el conjunto de resultados.
Por lo tanto, un conjunto de un race devuelve siempre un Array, que es el resultados de cada una de las tareas, si existe.

En el caso de que se conozca el siguiente task a ejecutar, éste recibe por parámetro este Array:
```javascript
var myProcedure = new Procedure();

myProcedure.add(function(done){console.log("Tarea A");done();});
myProcedure.add(function(done){console.log("Tarea B");done();});
myProcedure.add(function(done){console.log("Tarea C");done();});

myProcedure.race(); 

myProcedure.add(function(result,done){console.log("Result-race: ",result);done();});

myProcedure.launch();

```




###myProcedure.launch()
Lanza los paquetes de tareas de forma ordenada. Si han añadido tareas sin empaquetar, *.launch()* las empaqueta en forma de **queue**.
**Launch** permite tener control sobre los resultados y errores de los paquetes de tareas.

```javascript
myProcedure.launch(function(errors){
    if (errors){
        console.log("Finalizado con ERRORES", arguments);
    }else{
        console.log("Finalizado correctamente", arguments);
    }
});
```




--------------------------------------------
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
