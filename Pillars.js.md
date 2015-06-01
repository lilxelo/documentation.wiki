carpeta templates fuera
ya no tiene soporte templates, soporte a jade. El soporte lo da tempalted. 
el html está metida a pelotas, se hace a mano: es la de error etc. 
jade ya no requiere jade. 

examples. un solo ejemplo que es overview, que es la vista general. 
laguages: traducciones de las diferentes cosas que tiene pillars.
lib - librerias adicionales que incluye pillas. son 4- httpservice es la nueva. sirve para crear servidos http y https


plugins- pluginsd que trae pillars. hay que ver si traerá sesiones, hay que reescribirla para uqe no utilice mongo. 
account ya no está como plugin.

En un proyecto Pillars.js tiene que haber un directorio logs a la misma altura que el fichero de app.js. Esto lo hace pillars.js mediante crier. 


----------------------------
viendo el overview
- project.services.get('http').configure({port:3000}).start();
services es un OA. están los servicios declarados en el sistema o instalados. asociados al proyecto.

Pillars.js trae ya por defecto el servicio http configurado para el puerto 80. por lo que al inicio tan solo hay que capturarlo y arrancarlo. Por defecto trae el puerto 80.

La clase HttpService detecta si le pasas key, si le pasas key te crea un servicio https. 