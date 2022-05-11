### Get Start with Trace/Debug
You can use trace/ debug to show output by click to button show/hide dockpanel or open AddinManager:
![Revit_m2LbJWTGqC](https://user-images.githubusercontent.com/31106432/167472301-ca46f411-66a8-46cd-8716-adc76f4fee35.png)

- Use in AddinManager tab Listener.

![Revit_iYyZQIi2Lh](https://user-images.githubusercontent.com/31106432/167472343-24c37d28-03b8-483b-bb70-e168e37f1660.png)

- Use in Dockpanel.

![NoKS5nfKtL](https://user-images.githubusercontent.com/31106432/167472460-2393bfa3-a04e-4b70-9355-730455233388.png)


### Write a Debug/Trace
You can use all function from micrsoft to [Debug](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace?view=net-6.0) or [Trace](https://docs.microsoft.com/en-us/dotnet/api/system.diagnostics.trace?view=net-6.0) result
#### Debug

![image](https://user-images.githubusercontent.com/31106432/167761418-275edf9f-5215-4941-859c-be89a1c09b4d.png)
![image](https://user-images.githubusercontent.com/31106432/167761461-be2cc115-c0bf-43e2-8802-b25c2539ad0d.png)
![image](https://user-images.githubusercontent.com/31106432/167761538-e68d4b5a-2e54-4fd6-bdb0-3b5fb370c3e7.png)
![image](https://user-images.githubusercontent.com/31106432/167761625-ff2d8048-c41d-4a05-a9c8-b3ff053f3114.png)
#### Trace
![image](https://user-images.githubusercontent.com/31106432/167761711-05970362-4f08-4dfd-a79f-5d96c39dae70.png)
![image](https://user-images.githubusercontent.com/31106432/167761742-7c68fee6-90f2-4c41-b0ee-a8e376792440.png)
![image](https://user-images.githubusercontent.com/31106432/167761762-874a1c6a-a564-476d-b64c-93372ea8bd2a.png)

#### Example :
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

- Debug Propeties value of element and show property name, value: 
```cs
[Transaction(TransactionMode.Manual)]
    public class TestElementInfo : IExternalCommand
    {
        public Result Execute(ExternalCommandData commandData, ref string message, ElementSet elements)
        {
            UIDocument uidoc = commandData.Application.ActiveUIDocument;
            Reference r = uidoc.Selection.PickObject(ObjectType.Element, "Select an element");
            Element element = uidoc.Document.GetElement(r);
            Type type = element.GetType();
            foreach (PropertyInfo propertyInfo in type.GetProperties())
            {
                try
                {
                    Debug.WriteLine($"Property: {propertyInfo.Name}:{propertyInfo.GetValue(element, null)}");
                }
                catch (Exception e)
                {
                    Debug.WriteLine($"Error Properties {propertyInfo.Name}: {e.Message}");
                }
            }
            return Result.Succeeded;
        }
    }
```
![Revit_QpQBSrfv0C](https://user-images.githubusercontent.com/31106432/167680697-94a62f64-a4ff-41de-90a9-a2b408b66b3f.gif)

