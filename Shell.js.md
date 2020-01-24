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
/* usa la librería interna de nodejs child_proccess
 que se ejecuta comandos por la consola cmd u otra, esta ejecutara 
 el comando con sus respectivos args
 que darán como resultado la generación de los archivos */
promise runCommand();
```