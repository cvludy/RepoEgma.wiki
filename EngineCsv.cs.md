### EngineCsv.cs
```c#
```
```c# 
   class EngineCsv
```

#### Atributos de clase


```c#
 /*Se guarda los datos recuperados de la base de datos en table, el formato que devuelve la consulta
 se guarda en este objeto*/
 private DataTable table;

/* Es un atributo de la clase ManagerFiles, con el cual se construye un objeto que manipule la creación, eliminación y
 escritura para crear los archivos .csv */
 private ManagerFiles mf; 

/* almacena la cantidad de columnas de la tablas de la base de datos*/
 private int _sizecol;

/* almacena un vector de los nombres que tendrán las columnas al generarse los archivos .csv*/
 private string [] columns;
```

#### Métodos de clase
```c#
/*constructor que recibe por parámetros una DataTable con la data que retorno la base de datos y lo asigna a 
el atributo de la clase table*/
 public EngineCsv(DataTable inputtable);

/*crea el archivo .csv obteniendo como parámetro el path o la ruta donde se creara el archivo,
esta ruta es la que viene del vector de args*/
 public void  CreateFileCsv(string path);

/*asigna a _sizecol y columns la cantidad de la columnas de la tabla y
 un vector con las columnas de la base de datos, el parametro generalscolumns trae un string  de la forma 
 "FECHA  \"fecha cuenta de balance\", DiaSemana    \"dia semana\".....",
 se convierte en vector partiendo el string por el caracter ","
 quedando de la forma [ "FECHA  \"fecha cuenta de balance\"", ", DiaSemana    \"dia semana\""]*/
 public void SetColumns(int size,  string  generalscolumns);

/*llena el archivo con los datos de la base de datos*/
 public void FillFile();

/*usa el atributo columns es el vector que contiene la información de esta forma
 [ "FECHA  \"fecha cuenta de balance\"", ", DiaSemana    \"dia semana\""] generada por SetColumns();
 y obtiene solo el nombre de la columna mas legible es decir
toma día semana en vez de DiaSemana o fecha cuenta de balance en vez de FECHA y
 lo coloca en nuevo vector de la forma
[fecha cuenta de balance , día semana] */
 private string [] PrepareData(int size, string [] columns);

/*este método añade al archivo creado la primera linea del archivo, agregando las columnas de la tabla de la
 base de datos*/
 private void WriteColumns(string [] columns);

/*escribe la data de la base de datos en el archivo después de las columnas*/
 private void WriteData();

/*cierra el archivo para que no se consuma mas memoria*/
 public void CloseFile();
```

#### Referencias externas de ayudas
[obtener datos de un Datatable](https://www.kyocode.com/2018/09/obtener-datos-de-datatable-c/)