#### Program.cs
```c#
/* entrada de ejecución a la aplicación */
class Program;
```

#### Atributos
```c#
 /* atributo que permite ejecutar todas las acciones de generación de archivos*/
  private static int ENV_GET_ALL = 1;
```

#### Métodos 
```c#
 /*único método de esta clase, que es la entrada a la ejecución del programa*/
 static void Main(string[] args);

/*cuerpo del metodo*/
  static void Main(string[] args)
  {
     for (int i = 0; i < args.Length; i++)
     {
       Console.WriteLine(args[i]);
     }
           
     /*hace uso de la clase Param para partir el vector de args y colocar el valor de cada uno
     de ellos en las variables locales*/
     Param parm = new Param(args);
     int option = parm.GetOption();
     string path = parm.GetPathExecuteProc();
     string pathcsvc = parm.GetPathClient();
     string pathcsvc2 = parm.GetPathPoint(); 
     string pathcsvc3 = parm.GetPathProvider();
 
     OracleCon connection = new OracleCon();
           
     connection.CreateConnection();         

     if (option == ENV_GET_ALL)
     {
       /*hace uso de la clase ManagerFiles para la manipulación de archivos*/
       /*este primer archivo que crea es para saber si la ejecución del proceso fue exitosa
       el archivo contiene un mensaje como:
       0OK- Para las fechas 09/01/2020,10/01/2020, 11/01/2020, el cual se usa
       en el servicio de nodejs para ver si envía los archivos al servidor FTP, para saber mas 
       diríjase a la documentación del servicio de nodejs */
       ManagerFiles mf = new ManagerFiles(path);
       string result = connection.Procedure();
       Console.WriteLine(result);
       /* siempre debe borrar los archivos existen, ya que sino se borra 
       dejara lo que existe y añadira el nuevo contenido, y se quiere siempre
       que haya nuevo contenido*/
       mf.DeleteFileIfExits();
       /*crea el archivo y permite escribir sobre el*/ 
       mf.CreateBuffer();
       /*escribe en el archivo el resultado del procedimiento*/
       mf.WriteFile(result);
       mf.CloseFile();
      
       /*ejecuta la consuta SQL para los archivos .csv, de saber que
       un archivo csv es aquel que su formato se representa de la siguiente manera:
       
       año,dia,mes,nombre
       2020,01,09,juan
       2001,02,11,pedro
       2012,02,23,lucas
       
      va separado por comas ",", al guardar un archivo con este formato, en
      extensión .csv ya tiene un archivo .csv y que puede abrirse con excel, 
      el trabajo de EngineCsv es tomar la data y las columnas de la BD y
      convertirlo a ese formato de la forma en ya se explico. 
      */
      /*crea el archivo client.csv*/
       var table = connection.Query(connection.GetClientsSql());
       EngineCsv engine =  new EngineCsv(table);
       engine.CreateFileCsv(pathcsvc);
       engine.SetColumns(26, OracleCon.COLUMNSCLIENTS);
       engine.FillFile();
       engine.CloseFile();

      /*crea el archivo pointer.csv*/ 
       table = connection.Query(connection.GetPointersSql());
       engine = new EngineCsv(table);
       engine.CreateFileCsv(pathcsvc2);
       engine.SetColumns(23, OracleCon.COLUMNSPOINTERS);
       engine.FillFile();
       engine.CloseFile();
       
      /*crea el archivo provider.csv*/
       table = connection.Query(connection.GetProvidersSql());
       engine = new EngineCsv(table);
       engine.CreateFileCsv(pathcsvc3);
       engine.SetColumns(22, OracleCon.COLUMNSPROVIDERS);
       engine.FillFile();
       engine.CloseFile();

     }
  }
```