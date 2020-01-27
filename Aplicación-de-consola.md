Esta pequeña aplicación tiene como objetivo obtener los datos de la base de datos, en este caso ludycommerce EMGESA,
con el fin de generar unos 3 archivos llamados cliente, punto, provedor con extensión .csv, para saber el porque se tomo esta decisión ir a [¿Porque una app de escritorio?](https://github.com/cvludy/RepoEgma/wiki/%C2%BFPorque-2-Aplicaciones-distintas%3F).

Esta aplicación fue desarrollada en C# usando el proyecto consola para la versión de net framework 4.0 y IDE Visual Studio 2010.

Es un único fichero de extensión .exe, que solo se ejecuta en plataformas windows probado su correcto funcionamiento en versiones de windows 7 y 10.

Ejecutando un comando por una consola de windows como CMD o GIT o cualquier otra.
```CMD
 start generateFilesBD.exe --pathc=C:\Users\Administrador\data\client.csv 
 --pathpro=C:\Users\Administrador\data\provider.csv
 --pathpo=C:\Users\Administrador\data\point.csv
 --pathexe=C:\Users\Administrador\data\executeproc.txt --option=1

```
esta siempre es la forma en que deben pasarse los args, de lo contrario la aplicación puede fallar.

- --pathc=C:\Users\Administrador\data\client.csv  -> 0
- --pathpro=C:\Users\Administrador\data\provider.csv -> 1
- --pathpo=C:\Users\Administrador\data\point.csv -> 2
- --pathexe=C:\Users\Administrador\data\executeproc.txt -> 3
- --option=1 -> 4


El comando "start" es utilizado para ejecutar aplicaciones .exe, ahora bien luego del nombre hay unas rutas de carpetas de windows finalizando cada una de ellas con el nombre de un archivo tales como client.csv, provider.csv, esto significa que la aplicación de consola requiere estas rutas.

Cada ruta se compone de dos partes observemos la siguiente
"--pathc=C:\Users\Administrador\data\client.csv"
comienza con un --pathc, esto significa el nombre de la ruta y lo que viene despues del = es la ruta donde se guardaran los archivos generados por la aplicación, en este caso el archivo client.csv

hay que tener en cuenta que el nombre --pathc es un nombre inventado por el desarrollador no es ningun comando del sistema al igual que todos los demás, lo que vale es lo que esta después del "=" que son las rutas donde se guardaran los archivos que genera la aplicación.

Una aplicación de consola como la siguiente: 
``` c#
class TestClass
{
    static void Main(string[] args)
    {
        
        Console.WriteLine(args.Length); // Muestra la cantidad de argumentos de args.
        Console.WriteLine(args[0]); // --pathc=C:\Users\Administrador\data\client.csv 
        Console.WriteLine(args[1]); // --pathpro=C:\Users\Administrador\data\provider.csv
        Console.WriteLine(args[2]); // --pathpo=C:\Users\Administrador\data\point.csv
        Console.WriteLine(args[3]); // --pathexe=C:\Users\Administrador\data\executeproc.txt
        Console.WriteLine(args[4]); // --option=1

    }
}

```
Al ejecutar esta pieza de código a través de la consola (para esta ejecución ya debe de ser una aplicación compilada ver  
[como compilar una aplicación de escritorio](https://github.com/cvludy/RepoEgma/wiki/Compilar-App-y-agregar-args-al-DEBUG) o como  se puede realizar con el debug de visual studio, para eso ver [agregar args en la depuración](https://github.com/cvludy/RepoEgma/wiki/Compilar-App-y-agregar-args-al-DEBUG)) se imprimirán los args como se muestra en el código comentado "args es un vector de tipo string"
después del nombre del programa a ejecutar, lo que sigue serán los args cada argumento seguido de un espacio en blanco corresponderá a una posición del vector args.

para el ultimo argumento --option=1, es el valor que se utiliza para ejecutar todos los procedimientos necesarios que generan los archivos.

Este programa contiene los siguientes archivos que a su vez son clases:
- [EngineCsv.cs](https://github.com/cvludy/RepoEgma/wiki/EngineCsv.cs)
- [ManagerFiles.cs](https://github.com/cvludy/RepoEgma/wiki/ManagerFiles.cs)
- [OracleCon.cs](https://github.com/cvludy/RepoEgma/wiki/OracleCon.cs)
- [Params.cs](https://github.com/cvludy/RepoEgma/wiki/Param.cs)
- [Program.cs](https://github.com/cvludy/RepoEgma/wiki/Program.cs)
- [Properties.cs](https://github.com/cvludy/RepoEgma/wiki/Properties.cs)
 
##### puede dar click en alguno de esos archivos para profundizar en el código de la aplicación 
