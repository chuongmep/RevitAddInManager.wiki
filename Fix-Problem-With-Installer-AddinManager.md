### Problem when user delete some dll in directory and want restore
**Solution** :
- Download last version at [Release Last](https://github.com/chuongmep/RevitAddInManager/releases/latest)
- Open again file msi and click repair

![RepairRemoveAddin](https://github.com/chuongmep/RevitAddInManager/blob/dev/pic/RepairRemoveAddin.png)

### Problem with load some assembly dependent
 - Let add this when you load command. With application, you can create a function and push it to startup.
```cs
string assPath = Assembly.GetExecutingAssembly().Location;
string? dirPath = Path.GetDirectoryName(Path.GetFullPath(assPath)) ?? null;
AppDomain.CurrentDomain.AssemblyResolve += (sender, args) =>
{
    var assemblyName = new AssemblyName(args.Name);
    if (!string.IsNullOrEmpty(dirPath))
    {
        var assemblyPath = Path.Combine(dirPath, assemblyName.Name + ".dll");
        if (File.Exists(assemblyPath) == false) return null;
        var assembly = Assembly.LoadFrom(assemblyPath);
        return assembly;
    }
    return null;
};
```