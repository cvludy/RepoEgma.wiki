#### Server NodeJS

Esta es una aplicación que se comunica como lo muestra el gráfico de la arquitectura [En home](https://github.com/cvludy/RepoEgma/wiki) se comunica con:
- Servidor FTP donde se guardan los archivos generados por la [aplicación de consola](https://github.com/cvludy/RepoEgma/wiki/Aplicaci%C3%B3n-de-consola).
- Esta es una aplicación Https que se comunica no por API Rest, sino por Socket.io
 para transmitir data en tiempo real, la comunicación es bi-direccional con la aplicación y exactamente con la
opción de Hora-Ftp del menú de configuración de Ludycommerce Emgesa, haciendo 2 cosas principalmente, mantener un log de todo lo que ocurre en el servicio de nodejs es decir si se ejecuto el proceso de la BD, los días en que se ejecuto, los archivos que se generaron y se enviaron al servidor FTP. 
- Usa Mysql para almacenar los logs generados y consultarlos cada vez que se acceda a la opción Hora-FTP
- Usa la consola de comnandos para ejecutar la aplicación de consola y que se generen tanto el archivo de la ejecución del procedimiento como los archivos .csv

las librerias externas utilizadas se encuentran en el archivo package.json
```js
  "dependencies": {
    "ftp": "^0.3.10", // cliente del protocolo ftp para envio de archivos
    "mysql2": "^1.6.5", // cliente de la base de datos mysql
    "node-schedule": "^1.3.2", // permite la ejecución de tareas por estampillas de tiempo
    "socket.io": "^2.2.0", // se utiliza para socket.io
  }

/* también esta en el servidor productivo un paquete llamado pm2 debido a que fue
 instalado de forma global no pertenece al proyecto sino a todos los proyectos nodejs
 que se creen y quieran utilizarlo. pm2 es un administrador de procesos de aplicaciones nodejs */
```
debe estar en la raíz del proyecto para ejecutar este comando o desde un lugar donde pueda ubicar el nombre del archivo principal
```CMD
 pm2 start ScheduleApp.js -l

```
para ver el log que genera la aplicación ejecutar
```CMD
 pm2 logs
```

##### Clases y Archivos utilizados en el proyecto
- [ScheduleApp.js](https://github.com/cvludy/RepoEgma/wiki/ScheduleApp.js)
- [FtpClient.js](https://github.com/cvludy/RepoEgma/wiki/FtpClient.js)
- [Logger.js](https://github.com/cvludy/RepoEgma/wiki/Logger.js)
- [Shell.js](https://github.com/cvludy/RepoEgma/wiki/Shell.js)
- [time.json](https://github.com/cvludy/RepoEgma/wiki/time.json)
- [SSL](https://github.com/cvludy/RepoEgma/wiki/SLL)

#### Links de las librerías externas utilizadas

- [node-schedule](https://www.npmjs.com/package/node-schedule)
- [socket.io npm](https://www.npmjs.com/package/socket.io)
- [socket.io web oficial](https://socket.io/)
- [ftp](https://www.npmjs.com/package/ftp)
- [mysql2](https://www.npmjs.com/package/mysql2)

#### recomendaciones sobre el SVN
cuando descargue el proyecto del svn asegurese de antes de ejecutar la aplicación ejecute el comando
```CMD
npm install 
```
esto tomara el archivo package.json e instalara las librerías externas y dependencias de nodejs en la carpeta
node_modules, si esto no se hace la aplicación se se ejecutara, y cuando valla subir un cambio al svn debe borrar la carpeta node_modules para que no suba esa cantidad de archivos al svn, luego de subir al svn vuelva a ejecutar el comando 
```CMD
npm install 
```
esto es porque la carpeta node_modules son una cantidad considerables de archivos .js y .json que demorar al realizar cada commit o cada update sobre el proyecto.
