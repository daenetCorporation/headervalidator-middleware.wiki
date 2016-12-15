# What is Header Validator
Header Validator validates the header in Hypertext Transfer Protocol(http).
# How to add Nugetpackage to the solution
Clone the project in the visual studio and then add the nuget package to the solution.
Build the solution and open the prompt window by navigating to your solution, then type the following command
```dotnet pack``` 
![](https://github.com/daenetCorporation/headervalidator-middleware/blob/master/HeaderValidatorApp/Images/HeaderValidatorPack.png)
It will creat the .nupkg files in the debug folder of HeaderValidatorMiddleware. Now just copy these two files to anywhere on your system in a folder.
![](https://github.com/daenetCorporation/headervalidator-middleware/blob/master/HeaderValidatorApp/Images/ManageNuget.png) By clicking right on the references of HeaderValidatorDemoApplication in visual studion, go to the Manage Nuget Packages option and after that insert the path of the folder where you saved the .nupkg files.
![](https://github.com/daenetCorporation/headervalidator-middleware/blob/master/HeaderValidatorApp/Images/PathofFiles.png) It will show you the nuget package of HeaderValidatorMiddleware finally install the nuget package.
