#### Carpeta SSL 

La carpeta de nombre SSL en el directorio del servicio de nodejs, existen unos archivos que son los que se utilizan para colocar un servidor con comunicaciones https, estos archivos se obtienen cuando se paga el servicio, deben pedirlo siempre al ingeniero encargado de reestructurara de la empresa.

El servidor de nodejs es https, esto se tuvo que realizar ya que la aplicación de ludycommerce emgesa funciona bajo https, por lo tanto toda comunicación externa que se tenga con ludycommerce emgesa debe ser en https de lo contrario no podrá realizar ni recibir peticiones de servidores externos.

deben recordar que el servicio https expira, así que de deben cambiar los archivos por los nuevos que les proveerá la empresa a quien contrataron para obtener el certificado https.

ese cambio se realiza en el archivo ScheduleApp.js al inicio de los includes.   