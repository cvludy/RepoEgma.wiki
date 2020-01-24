#### Shell.js

```js
class Shell;
```

#### Atributos
```js
 /* es el comando que se ejecutara en la shell del sistema operativo */
 this.cmd 
```
#### Métodos 

```js
/* usa la librería interna de nodejs child_proccess con el cual puede ejecutar
 comandos que normalmente se ejecutan por la consola cmd u otra, esta ejecuta
 el comando para ejecutar la aplicación de consola con sus respectivos args
 que darán como resultado la generación de los archivos */
promise runCommand();
```