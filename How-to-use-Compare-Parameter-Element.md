# User Interface Add-in: 

![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/ff8604c1-3d5d-4334-a637-c5645a4c0694)

# User Interface Tool :

![Revit_JdiIbPimOW](https://github.com/chuongmep/RevitAddInManager/assets/31106432/d087dd1a-8aaf-4719-a254-b2a983a0a43a)

# How to Use this tool : 

- From ribbon, click to select two element.
- Select two element you want compare : 
- The user interface will show difference parameter between two element.
- Toggle to invert compare between two element selected.
- Export to export result compared. 
- Use context menu to select again or snoop from external tool.

# Result meaning : 

- Difference between instance parameter and type paramenter of two element 
- The row have Color `Firebrick` meaning it is parameter exist in element1 but not exist in element2 

# Context Menu : 

- Select Element1 : Element with Value1 will select in Revit 
- Select Element2 : Element with Value2 will select in Revit 
- Snoop Element : The tool external will snoop two element.

![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/d141ed0e-5b73-4b0d-9ff4-d0b08f2b939d)

# Toggle.

Toggle will allow you can invert compare between Element1 with Element2 without reselsection.

![Revit_jUVYuFhkIc](https://github.com/chuongmep/RevitAddInManager/assets/31106432/2f165042-7ca8-4b6b-85c1-e5bdaf53bce8)

# Export Csv : 

Export Csv will export also depend on your result result from textbox. Example, you want export `Area` value, you just need search Area and click export.In case you want export all parameter difference, just without no search.

- SheetName : Element1-Element2
- Name : Parameter Name
- Type : Parameter Type
- Value 1 : Value of this parameter in Element1
- Value 1 : Value of this parameter in Element2


![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/34fb6c36-dd17-4a90-9f02-249627849c53)

# Disclaimer

This tool is just a quick look and a simple comparison, not a everything comparison, so feel free to collaborate if you need further customization.

Enjoy Coding :) 