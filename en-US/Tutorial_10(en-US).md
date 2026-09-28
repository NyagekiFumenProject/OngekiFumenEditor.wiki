This application uses [MEF](https://learn.microsoft.com/en-us/dotnet/framework/mef/) as the plug-in framework, and then encapsulates it into an `IoC` global class to provide to users.
Users can get the desired implementation for use through `IoC.Get()` and `IoC.GetAll()`.

Plug-in packages are in folders. To load a plug-in, users need to insert the folder of this plug-in package into the `Plugins` folder in the root directory of the editor program.
![image](https://user-images.githubusercontent.com/7549173/168474454-37321a7f-c008-4c0c-93af-c16b571e7feb.png)

How to write a plug-in? You only need to write a C# class library, and then construct it according to the above folder when generating.