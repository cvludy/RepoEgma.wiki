#### OracleCon.cs
```c#
class OracleCon;
```

#### Atributos
```c#
/* parámetros de conexión a la base de datos*/
/*se coloca ***** porque no debe ser expuesta esta información ya que es delicada*/
private String User = "********";
private String Password = "***********";
private String Host = "***************";
private String Services = "***********";
private String Port = "********";

/*objeto del cliente de la conexión con la base de datos*/
private OracleConnection con;

/*cadena de texto con el nombre de las columnas de las tablas los "..." 
significan que hay muchos mas al rededor de 20 columnas para
 cada atributo de estos, pero es necesario colocarlos todos aquí */

public static readonly String COLUMNSCLIENTS = 
	"FECHA                   \"fecha cuenta de balance\","+
	"DiaSemana               \"dia semana\","+
	"......" + 
        "......" + 
	"AJCTAPOSMBT             \"Ajus CuentaPositiva mbtu\","+
	"AJCTANEGMBT             \"Ajus CuentaNegativa mbtu\","+
	"AJBAMBTU                \"AJUS CUENTA BALANCE MBTU\"";

public static readonly String COLUMNSPROVIDERS =
	"FECHA                   \"fecha cuenta de balance\"," +
	"DiaSemana               \"dia semana\"," +
        "....." +
        "......" + 
        "AJBAMBTU                \"AJUS CUENTA BALANCE MBTU\"";

public static readonly String COLUMNSPOINTERS =
	"FECHA                \"fecha\"," +
	"DiaSemana          \"dia semana\","+
        "PUNTSERVI          \"punto servicio\","+
	"NOMINIMBT          \"Nomi Cliente mbtu\","+
	"NOMPERDMBT         \"Nomi Perdidas mbtu\","+
	"......" + 
        "......" + 
	"AJCTAPOSMBT        \"Ajus CuenPositiva mbtu\","+
	"AJCTANEGMBT        \"Ajus CuenNegativa mbtu\","+
	"AJBAMBTU           \"AJUS CUENTA BALANCE EN M\"";
```

#### Métodos 
```c#

 /* crean una consulta SQL haciendo uso de los atributos de clase como nombre de los campos que quieren seleccionar */
/*cada uno de los metodos Get... es la consulta que servirá para obtener los datos de la BD y estos datos que obtiene
se usan para crear los archivos .csv por cada Get un archivo es decir serian 3 archivos en total */
 public  string  GetClientsSql();
 public string  GetPointersSql();
 public string GetProvidersSql();

/*crea un string de conexión a la base datos */
 public string UrlConnection();

/*crea la conexión con el cliente de la base de datos */
 public void CreateConnection();

/*Ejecuta las sentecias SQL devueltas por los Get... y obtiene la data en forma de DataTable*/
 public DataTable Query(string sql);

/*Ejecuta un procedimiento almacenado que llena las tablas de la BD
 de donde se obtiene la información, esta llamada debes ser primero antes de 
cualquier consulta SQL */
 public string Procedure();
```
