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
    "cookie-parser": "~1.4.3", 
    "debug": "~2.6.9",
    "express": "~4.16.0",
    "ftp": "^0.3.10",
    "http-errors": "~1.6.2",
    "morgan": "~1.9.0",
    "mysql2": "^1.6.5",
    "node-schedule": "^1.3.2",
    "oracledb": "^3.1.2", // 
    "pug": "2.0.0-beta11", // dependecia de express 
    "socket.io": "^2.2.0", // se utiliza para socket.io
  }

```