#### Param.cs
Esta clase devuelve cada unos de los argumentos pasados por la linea de comando de forma individual
```c#
 class Param
```
#### atributos 

```c#
 private string []args; /*el atributo args guarda la copia de el args obtenido en el main */
```

#### métodos 
```c#
  /*constructor asigna p_args a args */
  public Param(string [] p_args);

  /*busca en cada posición del vector el arg y lo vuelve a partir por el caracter "=" es decir si 
  viene el arg --pathc=C:\\Users\\Ismael_Cabana\\client.csv quedaría de la forma 
  ["--pathc","C:\\Users\\Ismael_Cabana\\client.csv"] y retornara la posición 1 de este vector es decir 
  "C:\\Users\\Ismael_Cabana\\client.csv" y así para cada uno de los argumentos*/
  private string BreakArgs(int index);
  /*los args pasados al programa siempre son 5:
   4 rutas
   1 opción
   y se deben pasar en el mismo orden explicado ya anteriormente
 */
  /*obtiene el arg en el indice 0 */
  public string GetPathClient();

  /*obtiene el arg en el indice 1 */
  public string GetPathProvider();

  /*obtiene el arg en el indice 2 */
  public string GetPathPoint();

  /*obtiene el arg en el indice 3 */
  public string GetPathExecuteProc();

 /*obtiene el arg en el indice 4 */
  public int GetOption();
  

```