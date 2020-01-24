#### ManagerFiles.cs
```c#
class ManagerFiles;
```



#### Atributos
```c#
/*con este objeto como atributo proporcionado por las librerías de c#
 se obtiene lectura, escritura, creación de archivos*/
 private StreamWriter buffer;

/*se almacena el path que viene de los métodos de Param.cs */
 private string pathfile;

```


#### Métodos
```c#
/*constructor que asigna el path de Param.cs a el atributo de clase pathfile*/
 public ManagerFiles(string path);

/*crea el archivo y permite escribir sobre él*/
 public void CreateBuffer();

/*se escribe un texto en el archivo*/
 public void WriteFile(string text);

/*borra el archivo especificado en caso de que exista*/
 public void DeleteFileIfExits();

/* cierra el flujo de escritura sobre el archivo*/
 public void CloseFile(); 

```
