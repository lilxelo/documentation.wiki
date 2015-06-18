Con Procedure controlamos la finalización de funciones, sin hacer uso del callback. Por lo tanto tenemos control sobre inicio y finalización de funciones. Podemos lanzar una función cuando otra finalice, pasando parámetros y con control de errores.


```javascript
var Procedure = require("procedure");

var procedure = new Procedure();
procedure
  .add(function(done){
    //Get a value from database
  })
  .add(function(done){
    //With the previous value, get another data from other table.
  })

  .launch(function(errors){
    if(!errors){           
      
    } else {
      //Show errors
    }
  });

```

Procedure cuenta con dos modos de añadir tareas
+ **Queue**: Lanzar n tareas de forma síncrona y ordenada, de forma que la tarea n sólo comenzará cuando la n-1 finalice, pudiendo la tarea n-1 'transmitir' a la tarea n parámetros y valores.
+ **Race**: Lanzar n tareas asíncronas de forma que en el momento que las n tareas finalicen, obtendremos el conjunto de resultados.