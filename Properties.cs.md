#### Properties.cs
 

```c#
/*esta es una clase que provee la informacion el procedimiento de la BD y
 también utiliza las fechas para las consultas
de la BD*/
 class Properties;
```
#### Atributos
```c#
/*Fecha hora y fin para ejecutar las consultas SQL y el procedimiento a la base de datos */
 public DateTime InitDate;
 public DateTime EndDate;

/*son necesarios estos atributos para ser pasados al procedimiento de la base de datos*/
 public readonly int  INUCLIENTE = -1;
 public readonly int INUNODO = -1;
 public readonly int INUPUNTO = -1;
 public readonly string ISBUSER = "MIGRACION";
 public readonly string ISBTERM = "MIGRACION";
 public readonly string ISBOPC = "MIGRACION";
```
#### Métodos 
```c#
/*constructor que inicializa las fechas en el momento en que se crea un objeto*/
 public Properties();

/*ya que el procedimiento de base de datos requiere que las fechas sean de la siguiente manera 
Día - 1, Día  D, Día+ 1, por ejemplo, si hoy fuera el día 10/01/2019 la
fecha de inicio seria 09/01/2019 y la final seria 11/01/2019 tomando un rango
de fechas del Día 09-11 3 días ayer, hoy y mañana*/

/*pero este método debe restar un día mas al Día-1 y es decir que seria 08-11 de esta forma
tomara del día 9-11 algo confuso, pero creo que es un detalle que se escapo al momento de
construir el procedimiento, este método solo es usado para cuando se ejecuta el procedimiento
de la BD */
 public void generateDate();

/*dado a la ligera dificultad del método anterior de que debe tomar el rango de fecha de inicio a fin,
siguiendo con el ejemplo del día 8-11, si estas fechas se le pasan a la consulta SQL
tomara 4 días y no los mismos tres que tomaría el procedimiento por esta razón
se crearon los siguientes dos métodos,que devuelve las fecha de inicio en Día-1 
para fecha de inicio y Día+1 para fecha de fin, es decir dando el rango de 9-11
para un total de 3 fechas como debería ser   */
 public string GetInitDateInString();
 public string GetEndDateInString();
 
```

 