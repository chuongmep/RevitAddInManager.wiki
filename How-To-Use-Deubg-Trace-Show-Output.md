### Write a Debug/Trace
```cs
 [Transaction(TransactionMode.Manual)]
    public class DebugTrace : IExternalCommand
    {
        public Result Execute(ExternalCommandData commandData, ref string message, ElementSet elements)
        {

            Debug.WriteLine($"This is a test debug Test");
            Trace.WriteLine("This is a test trace writeline");
            return Result.Succeeded;
        }
    }
```

### Use Color to show output
RevitAddin Manager use some type to show color like : Debug,Warning,Delete,Add,Mofidy
Code example: 
```cs
[Transaction(TransactionMode.Manual)]
    public class ColorWriteLine : IExternalCommand
    {
        public Result Execute(ExternalCommandData commandData, ref string message, ElementSet elements)
        {
            Debug.WriteLine($"Warning: This is a warning");
            Debug.WriteLine($"Error: This is a error");
            Debug.WriteLine($"Add: This is a add");
            Debug.WriteLine($"Modify: This is a modify");
            Debug.WriteLine($"Delete: This is a delete");
            return Result.Succeeded;
        }
    }
```
- Result Color show in dockpanel revit:

![debugtraceoutputcolor](https://user-images.githubusercontent.com/31106432/167470951-6024e6c1-457e-4567-9128-f5345e1a45f2.png)

- Result color after open again AddinManager:

![Revit_eYEURiB6eM](https://user-images.githubusercontent.com/31106432/167472014-50a6c1e8-1d04-40b5-b77f-0646e0ec9391.png)

### Demo
![DebugTraceDemo](https://user-images.githubusercontent.com/31106432/167470745-4994d374-c1f1-4316-a7b7-e12d53680255.gif)
