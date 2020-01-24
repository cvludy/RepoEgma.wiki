#### Logger.js

```js
 class Logger;
```

#### Atributos

```js
 /*no pertenece realmente a la clase es una variable global que esta fuera del
 contexto de la clase que guarda el objeto de la conexión a mysql */
 let GlobalCon;

```

#### Métodos 

```js
 /*crea la conexión con la base de datos mysql, pasando le las credenciales necesarias
 y asignando el objeto conexión a GlobalCon*/
 getConnection();

/* inserta en la tabla el log su descripción y fecha de ejecución de ese log*/
 promise print(string);

/* realiza una consulta a la base de datos sobre la tabla que contiene el log y devuelve ese resultado*/
 promise getLog();
```