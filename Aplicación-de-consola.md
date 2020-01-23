Esta pequeña aplicación tiene como objetivo obtener los datos de la base de datos, en este caso ludycommerce EMGESA,
con el fin de generar unos 3 archivos llamados cliente, punto, provedor con extensión .csv, para saber el porque se tomo esta decisión ir a [link wiki]().

Esta aplicación fue desarrollada en C# usando el proyecto consola para la versión de net framework 4.0 y IDE Visual Studio 2010.

Es un único fichero de extensión .exe, que solo se ejecuta en plataformas windows probado su correcto funcionamiento en versiones de windows 7 y 10.

Ejecutando un comando por una consola de windows como CMD o GIT o cualquier otra.
```CMD
 start generateFilesBD.exe --pathc=C:\Users\Administrador\data\client.csv 
 --pathpro=C:\Users\Administrador\data\provider.csv
 --pathpo=C:\Users\Administrador\data\point.csv
 --pathexe=C:\Users\Administrador\data\executeproc.txt --option=1

```

#### Código en C# 
