
# Introduction 

Basically, this tool allows you quickly visualize difference parameter between two elements in Revit.

![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/33fedc7b-b9c4-4e57-9596-9c841ccd98ad)


# User Interface Add-in: 

![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/ff8604c1-3d5d-4334-a637-c5645a4c0694)

# User Interface Tool:

![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/8ce481d7-edc2-4762-ab81-582707ecd5f3)


# How to Use this tool: 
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

# Result meaning: 

1. Color Meaning

![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/cb9822d2-15f7-4fac-b4b9-7a1015b5db11)

2. Similarity Number Meaning:

Cosine Similarity measures the cosine of the angle between two embeddings. When the embeddings are pointing in the same direction the angle between them is zero so their cosine similarity is 1 when the embeddings are orthogonal the angle between them is 90 degrees and the cosine similarity is 0 finally when the angle between them is 180 degrees the the cosine similarity is -1.

![2675b5134883f1b43332b619f6fa5ba036264040](https://github.com/chuongmep/RevitAddInManager/assets/31106432/756ebef9-1cab-443a-aafd-9ce5b31dfd4b)

![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/12847a89-0e4e-4114-b3e4-9149a1272df0)

Example : 
- 🤧🤧 compare with 🤧 : Similarity score is 0.5
- 😊😊😊compare with 😂 : similarity score is 0
- -1 is another case.

# Context Menu : 

1. Selecting Element1:

When you select "Element1," it will highlight the corresponding element with "Value1" in Revit.

2. Selecting Element2:

When you select "Element2," it will highlight the relevant element with "Value2" in Revit.

![Revit_jRoNnWmBLK](https://github.com/chuongmep/RevitAddInManager/assets/31106432/83538422-fe99-424c-b180-4199fbbba955)



3. Snooping Elements:

To inspect both elements in more detail, you can use an external tool to snoop their properties and attributes.

![explorer_S7F9U3RHLT](https://github.com/chuongmep/RevitAddInManager/assets/31106432/cebd8763-9930-4889-9794-d4e7981177f1)

# Toggle.

The toggle feature enables you to invert the comparison between Element1 and Element2 without requiring reselection.

![Revit_fwMaNDeZ4s](https://github.com/chuongmep/RevitAddInManager/assets/31106432/db01aa67-12d0-44a3-b74d-20eb9f08876e)

Note : When you click toggle selection element also invert.

![MagicGIF](https://github.com/chuongmep/RevitAddInManager/assets/31106432/83db18bc-0649-4285-a9fe-bdf899c420a7)


# Export Csv : 

Export Csv will export also depend on your result result from textbox. Example, you want export `Area` value, you just need search Area and click export.In case you want export all parameter difference, just without no search.

![image](https://github.com/chuongmep/RevitAddInManager/assets/31106432/13279d69-8e64-4675-8418-1f1550edce76)

# Disclaimer

This tool is just a quick look and a simple comparison, not a everything comparison, so feel free to collaborate if you need further customization.

Enjoy Coding :) 

![MuaKissGIF](https://github.com/chuongmep/RevitAddInManager/assets/31106432/64ac5b73-368c-41ee-8a58-0dcde4ac6673)
