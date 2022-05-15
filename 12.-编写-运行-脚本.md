编辑器支持脚本功能，但是以插件的形式可选提供，如果用户需要脚本功能模块，则需要去[这里](https://github.com/NyagekiFumenProject/OngekiFumenEditorPlugins.EditorScriptExecutor)下载和使用。

## 安装
从Github Action下载的压缩包，一般来说只需要解压到编辑器程序根目录即可。

## 前置知识(不会你别用了)
* [C# 语法](https://dotnet.microsoft.com/en-us/learn/csharp)
* [C# 脚本格式](https://docs.microsoft.com/en-us/archive/msdn-magazine/2016/january/essential-net-csharp-scripting)

## 新建
![image](https://user-images.githubusercontent.com/7549173/168474725-6d2ac177-d152-4852-bb73-1ae29943721e.png)

## 编译
0. 编写脚本
1. 写完脚本后，建议先点击**检查脚本**，检查一下语法错误，此时并不会直接执行脚本内容。
2. 确定好无误后，选择编辑器目标(或者不需要编辑器作为目标)
3. 确定好无误后, 可以点击**运行脚本** ， 脚本代码那边可以通过全局类`ScriptArgs`的`TargetEditor`静态属性获取你钦定的编辑器目标对象
4. 等运行结果对话框

## 知识点
* 自己看项目代码