# User Interface Add-in: 

![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/ff8604c1-3d5d-4334-a637-c5645a4c0694)

# User Interface Tool :

![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/8ce481d7-edc2-4762-ab81-582707ecd5f3)


# How to Use this tool : 
1. Selecting Elements:
- Click on the ribbon to select two elements.
- Choose the two elements you want to compare.
2. Viewing Parameter Differences:
- The user interface will display the differing parameters between the two selected elements.
3. Inverting Comparison:
- Toggle the option to invert the comparison between the two selected elements if needed.
4. Exporting Comparison Results:
- To save the compared results, use the "Export" function.
5. Additional Options:

You can also utilize the context menu for further selections or utilize external tools for in-depth analysis.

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