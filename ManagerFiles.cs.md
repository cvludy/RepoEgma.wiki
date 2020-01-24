#### ManagerFiles.cs
```c#
class ManagerFiles;
```



#### Atributos
```c#
 private StreamWriter buffer;
 private string pathfile;

```


#### Métodos
```c#
 public ManagerFiles(string path);
 public void CreateBuffer();
 public void WriteFile(string text);
 public void DeleteFileIfExits();
 public void CloseFile(); 

```
