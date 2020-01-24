#### ScheduleApp.js

Archivo principal que hace uso de 
- FtpClient
- Shell
- Logger

librerías internas
- fs
- events
- https

#### Funciones
```js
 /*instancia un objeto de la clase logger y crea la conexión a la bd mysql*/
 let Logger = new Logg.Logger();
 Logger.getConnection();

/*crea un servidor https usando las credenciales del ssl que estan en la carpeta SSL*/
let http = require('https').createServer(credentials);

/*crea el servidor socket.io basado en el servidor https */
let socket = require('socket.io')(http, { origins: '*:*'});

/*Inicializa el objeto que permite realizar eventos hasta 300
 escuchas de eventos es decir llamadas a metodos .on("")*/
 let eventInternal = new event.EventEmitter(); 
 eventInternal.setMaxListeners(300);

/* Obtiene por defecto la hora de ejecutar la tarea que genera los archivos y los envía a el servidor FTP,
 coloca a la escucha el servidor socket a las llamadas o peticiones del cliente en este caso
 es la opción de hora ftp de ludycommerce EMGESA, esta a la escucha de que si se cambia la hora
actualiza la hora de la nueva ejecución.

inicializa el node-schedule, para que se ejecute a la hora proporcionada, 
envía la data del log para que la opción hora ftp se actualice en la tabla
 */ 
function initApp();

/*
crea una tarea de ejecución a la hora que se le pasa, esto lo hará cada día  
llamara al metodo runCommand de la clase Shell para que se ejecute la aplicación de consola
y genere los archivos, antes de llamar a los metodos que envian los archivos al servidor FTP realiza 
una comprobación de que el archivo executeproc contenga un resultado positivo "0OK" si viene asi
significa que el procedimiento ejecuto con exito y se pueden enviar los archivos .csv
archivo al servidor FTP*/
function initSchedules(hour);

/*define los eventos internos que ejecutan el llamado a la clase FtpClient y envía
 los archivos al servidor FTP */
function defineEvents();

/*se encarga de leer el contenido del archivo executeproc, que 
contiene el resultado de la ejecución del procedimiento de la base de datos de oracle
*/
function getProcessExecution();

/*recibe el nombre del archivo y ejecuta el método de la clase FtpClient que envia los archivos
al servidor FTP */
function callToFtpClient(file)
```
