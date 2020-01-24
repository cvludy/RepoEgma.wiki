#### FtpClient.js
```js
class FtpClient;
```

#### Atributos
```js
 /* atributo del objeto ftp*/
  this.ftp; 
```

#### Métodos 
```js
   /* establece la conexion con el cliente ftp, pasando sus credenciales*/
    constructor();

   /*recibe el nombre del archivo a enviar, este método ubica
   la carpeta data que es donde se guardan los archivos generados y
   los coloca en la carpeta donde este autorizado en el ftp */
    ftpSendFile(namefile);
```