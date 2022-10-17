Step By Step:

- Download file msi installer at [Last Release](https://github.com/chuongmep/RevitAddInManager/releases/latest)

![image](https://user-images.githubusercontent.com/31106432/177457414-bd4ef5cb-4972-4c23-8616-9a983fbf0457.png)

- A welcome startup, click next to continue:

![InstallWelcome](https://github.com/chuongmep/RevitAddInManager/blob/dev/pic/InstallWelcome.png)

- Click install to continue:

![next installer](https://github.com/chuongmep/RevitAddInManager/blob/dev/pic/InstallRealdy.png)

- Click finish to complete:

![install complete](https://github.com/chuongmep/RevitAddInManager/blob/dev/pic/InstalComplete.png)

- Select load option to load in revit: 

Revit checks security credentials of add-ins.If an add-in is not digitally signed with a certificate issued by a trusted certificate authority, Revit pops up a dialog when opening asking the user to confirm if he/she wants to load the application. The figure below shows an example of the security warning dialog when an unsigned add-in is detected. The user is presented with choices of: 
1) allowing the same add-in to always load from now on.
2) load only this time and ask again next time.
3) do not allow to load the add-in.See Detail at [code-signing-of-revit-addins](https://forums.autodesk.com/t5/revit-api-forum/code-signing-of-revit-addins/m-p/5981560).

Always Load: The file is from a publisher whom you know and trust. In the future, when you load this file or any other file signed by this publisher, it will be loaded without displaying this warning.

Load Once : You trust the current edition of the file and you want to load it now. If you load the file again in the future, the warning is repeated.

Do Not Load: Cancels the request to load the file.

![load option](https://github.com/chuongmep/RevitAddInManager/blob/dev/pic/AddinLoad.png)

- A button will show in tab addin with name Addin-Manager

![loaded addinmanager](https://github.com/chuongmep/RevitAddInManager/blob/dev/pic/Addin.png)

👉 Resolved Windows protected your PC.

![zHMOKxEzrn](https://user-images.githubusercontent.com/31106432/196066200-bbc08888-afc1-4e55-84d1-458b48b1d75a.png)

Solution : 
- Add file msi installer to zip file

![image](https://user-images.githubusercontent.com/31106432/196066251-5e288192-7a93-46b3-bdd4-4aa24791062d.png)

- Run msi in zip file :

![image](https://user-images.githubusercontent.com/31106432/196066282-5d1f3bb0-7a57-4b36-9984-297207db10c8.png)

- Do again step by step with start guideline on top 👆

