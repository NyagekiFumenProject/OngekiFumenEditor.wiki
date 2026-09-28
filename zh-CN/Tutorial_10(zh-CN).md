本项目使用[MEF](https://learn.microsoft.com/en-us/dotnet/framework/mef/)作为插件框架，然后封装成`IoC`全局类提供给使用者，
用户可以通过`IoC.Get()`和`IoC.GetAll()`得到想要的实现去使用。

插件包以文件夹为单位，用户加载插件，需要将此插件包的文件夹塞到编辑器程序根目录的Plugins文件夹内即可。
![image](https://user-images.githubusercontent.com/7549173/168474454-37321a7f-c008-4c0c-93af-c16b571e7feb.png)

如何编写插件？只需要写一个C#类库，然后生成时按照上边文件夹构造即可。

