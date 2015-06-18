# Procedure Class
*Simple JS async development, What promise?*
> La idea es evitar el infierno de callbacks en JS cuando existen funciones dependientes entre ellas, por lo que para que comience func2 tiene que finalizar func1, e incluso tendrán datos dependientes.

> Con Procedure se declara un Procedimiento, entendiendo un procedimiento como un conjunto de trámites que hay que realizar de forma **secuencial y ordenada** para completarlo. Veremos que también podemos ejecutar todos los trámites que componen el procedimiento de forma **paralela** y sabremos el momento de finalización de todos.

Con la Librería Procedure tenemos disponible la **Clase Procedure**, **Clase Queue** y la **Clase Race**, realmente las dos últimas son un subconjunto de la Clase Procedure. 

```javascript
require('procedure');
```

## Clase Queue
Esta clase permite crear una cola de "*trabajos*" *(un job es un objeto compuesto por función y argumentos)* que se ejecutarán de forma secuencial y ordenada mediante el método *.launch()*.

Las funciones que formen parte de los trabajos *jobs* a realizar, deberán **finalizar la ejecución con this.done()**.

 
```javascript
function Myhand(a,b,c){
  var job = this;
  console.log(a,b,c);
  job.done();
}

var queue = new Queue();

queue.jobs.push({func:Myhand,args:['B1','B2','B3']});
queue.jobs.push({func:Myhand,args:['B4','B5','B6']});
queue.jobs.push({func:Myhand,args:['B7','B8','B9']});
queue.handler = function(error){
  console.log("Finished!",error);
};

queue.launch();
```

Se crea un nuevo objeto queue y se le añaden trabajos (*jobs*), que son objetos compuestos por {*func* , *args*}, donde *func* es la función a ejecutar y *args* son los parámetros con los que se ejecutará *func* cuando sea su turno.
En *queue.handler* establecemos el handler que se ejecutará cuando toda la cola de *jobs* finalice. 
Mediante *queue.launch()* lanzamos toda la cola de *jobs* que se ejecutarán de forma **secuencial y ordenada**, tal cuan se insertaron. El primero en entrar será el primero en salir. *(FIFO)*

[Código del ejemplo en JSfiddle](http://jsfiddle.net/lilxelo/rukLcnno/)
### Instancia de Queue

```javascript
var queue = new Queue();
```
### Propiedades de Queue

+ **.jobs**: array de objetos del tipo {*func* , *args*}
+ **.handler**: manejador al que llegan los errores si los hubiere en la cola de procesos. Se llama tantas veces como errores existan. Si no hay errores, se llamará cuando finalice la cola de procesos.


### Métodos de Queue

+ **.done()**: método que debe ejecutar al finalizar una función que componga el array de *jobs*.
+ **.launch()**: Lanza la cola de procesos.

## Clase Race
Esta clase permite igualmente crear una cola de trabajos siguiendo la misma metodología, con la diferencia que las distintas funciones que componen la lista se ejecutarán de forma **concurrente** al ejecutar *race.launch()*, y por lo tanto sin tener en cuenta el orden en el que fueron agregados.

```javascript
var race = new Race();

race.jobs.push({func:Myhand,args:['A1','A2','A3']});
race.jobs.push({func:Myhand,args:['A4','A5','A6']});
race.jobs.push({func:Myhand,args:['A7','A8','A9']});
race.handler = function(error){
  console.log("Finished!",error);
};

race.launch()
```

[Código del ejemplo en JSfiddle](http://jsfiddle.net/lilxelo/nbz4rdc1/)


## Clase Procedure
Al instanciar un *procedure* se crea un objeto al que se añadirán mediante `.add()` funciones a ejecutar de forma secuencia y ordenada, o por el contrario en paralelo. 

### Construcción
```javascript
var procedure = new Procedure(*object*); 
```
+ *object*: objeto con parámetros. Estos parámetros estarán disponibles para todas las funciones añadidas al procedimiento.

### Propiedades

### Métodos
+ `.add(*func* [, *args*])`: añade al procedimiento una función y si es necesario los argumentos con los que la función será llamada.
+ `.queue([*handler*])`: se empaquetan todas las funciones añadidas a *procedure*, cuando se ejecute `.launch()` se ejecutarán todas estas funciones de forma **secuencial y ordenada**. 
+ `.race([*handler*])`: se empaquetan todas las funciones añadidas a *procedure*, cuando se ejecute `.launch()`, se ejecutarán todas estas funciones de forma concurrente.

### Ejemplos


**Ejemplo 1**
---
Ejemplo de un procedimiento con funciones declaradas en la misma declaración del procedimiento y con una variable global a la que tendrán acceso todos los subprocesos.
Este ejemplo se ejecuta en **modo race** es decir, todos a correr, no hay orden, pero si sabremos cuando han terminado todos los subprocesos.
Podrían ser funciones diferentes que acceden a un mismo dato.

```javascript
var procedure = new Procedure({counter:10}); // <- Initial data for share.
// Add handlers inline...
procedure
.add(function(){
  var job = this;
  var name = "Race[A][1]";
  console.log(name);
  job.data.counter++;
  job.done();
})
.add(function(){
  var job = this;
  var name = "Race[A][2]";
  console.log(name);
  job.data.counter++;
  job.done();
})
.add(function(){
  var job = this;
  var name = "Race[A][3]";
  console.log(name);
  job.data.counter++;
  job.done();
})
.add(function(){
  var job = this;
  var name = "Race[A][4]";
  console.log(name);
  job.data.counter++;
  job.done();
})
.add(function(){
  var job = this;
  var name = "Race[A][5]";
  console.log(name);
  job.data.counter++;
  job.done();
})
// Concurrent execution of pending jobs.
.race(function(error){
  if(!error){
    console.log("Race[A] finished!");
    console.log("Counter:",this.data.counter);
  }
});

```

[Código del ejemplo en JSfiddle](http://jsfiddle.net/lilxelo/3r2tu0dr/)


**Ejemplo 2**
-----
```javascript

var Myhand = function(name){
  var job = this;
  console.log(name);
  job.data.counter++;
  job.done();
};

var procedure = new Procedure({counter:10}); // <- Initial data for share.

procedure
.add(Myhand,"Queue[A][1]")
.add(Myhand,"Queue[A][2]")
.add(Myhand,"Queue[A][3]")
.add(Myhand,"Queue[A][4]")
.add(Myhand,"Queue[A][5]")


// Queue execution (in order) of pending jobs.
.queue(function(error){
  if(!error){
    console.log("Queue[A] finished!");
    console.log("Counter:",this.data.counter);
  }
})
;

// And finally launch!
procedure
.launch(function(error){
  if(error){ // Called by each error.
    console.log("One Error:",error);
  } else { // Called only if finished whitout errors.
    console.log("All finished");
    console.log("Counter:",this.data.counter);
  }
});


```

**Ejemplo 3**
En este ejemplo vemos como la Clase Procedure permite hacer uso de bucles para añadir el par *func*,*args* mediante el método `.add()`.
En este ejemplo se añaden 10 funciones y se empaquetan para ser ejecutadas en paralelo mediante el método `.race()`. Posteriormente se le añaden otras 10 funciones más y se empaquetan para ser ejecutadas en serie mediante `.queue()`. 
Se añaden otras 3 funciones más, pero no se empaquetan.

Finalmente mediante `.launch()`, se ejecuta el primer paquete programado, luego el segundo, y por último las tres funciones añadidas.

-----
```javascript

// Add repetitive jobs - Race version
for(var i=0;i<10;i++){ // <- Add repetitive jobs whith variable arguments.
  procedure.add(Myhand,"Race[B]["+i+"]");
}
procedure.race(function(error){
  if(!error){
    console.log("Race[B] finished!");
    console.log("Counter:",this.data.counter);
  }
});

// Add repetitive jobs - Queue version
for(var i=0;i<10;i++){
  procedure.add(Myhand,"Queue[B]["+i+"]");
}
procedure.queue(function(error){
  if(!error){
    console.log("Queue[B] finished!");
    console.log("Counter:",this.data.counter);
  }
});


// Add independent jobs
procedure.add(Myhand,"independent[X]");
procedure.add(Myhand,"independent[Y]");
procedure.add(Myhand,"independent[Z]");


// And finally launch!
procedure
.launch(function(error){
  if(error){ // Called by each error.
    console.log("One Error:",error);
  } else { // Called only if finished whitout errors.
    console.log("All finished");
    console.log("Counter:",this.data.counter);
  }
});
```

[Código del ejemplo en JSfiddle](http://jsfiddle.net/lilxelo/8vvw3duh/)

**Ejemplo 4**
En este ejemplo vemos que ocurre si hay errores en la ejecución de alguna función. 
----
```javascript
var Myhand = function(name){
  var job = this;
  console.log(name);
  job.data.counter++;
  job.done();
};
// Errors management
var procedure = new Procedure({counter:10}); // <- Initial data for share.
procedure
.add(Myhand,"Queue[C][1]")
.add(Myhand,"Queue[C][2]")
.add(function(){
  var job = this;
  console.log("Queue[C][3] Throw Error!...");
  try {
    var a = b;
    job.done();
  } catch(error) {
    job.error(error);
  }
})
.add(Myhand,"Queue[C][4]")
.add(Myhand,"Queue[C][5]")
.launch(function(error){
  if(error){
    console.log("One Error:",error);
  } else {
    console.log("All finished");
    console.log("Counter:",this.data.counter);
  }
});
```

[Código del ejemplo en JSfiddle](http://jsfiddle.net/lilxelo/Lshs5mco/)




