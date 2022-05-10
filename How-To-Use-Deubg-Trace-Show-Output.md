### Get Start with Trace/Debug
You can use trace/ debug to show output by click to button show/hide dockpanel or open AddinManager:
![Revit_m2LbJWTGqC](https://user-images.githubusercontent.com/31106432/167472301-ca46f411-66a8-46cd-8716-adc76f4fee35.png)

- Use in AddinManager tab Listener.

![Revit_iYyZQIi2Lh](https://user-images.githubusercontent.com/31106432/167472343-24c37d28-03b8-483b-bb70-e168e37f1660.png)

- Use in Dockpanel.

![NoKS5nfKtL](https://user-images.githubusercontent.com/31106432/167472460-2393bfa3-a04e-4b70-9355-730455233388.png)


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

