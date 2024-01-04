The editor supports Script

## Prerequisite knowledge (don’t use it if you don’t know)
* [C# syntax](https://dotnet.microsoft.com/en-us/learn/csharp)
* [C# scripting format](https://docs.microsoft.com/en-us/archive/msdn-magazine/2016/january/essential-net-csharp-scripting)

## Create a script file
![image](https://user-images.githubusercontent.com/7549173/168474725-6d2ac177-d152-4852-bb73-1ae29943721e.png)

## Compile
0. Writing your script
1. After writing the script, it is recommended to click **Check Script** to check for grammatical errors. The script content will not be executed directly at this time.
2. After confirming everything is correct, select the editor target (or do not need the editor as the target)
3. After confirming that everything is correct, you can click **Run Script**. In the script code, you can obtain your designated editor target object through the `TargetEditor` static property of the global class `ScriptArgs`.
4. Waiting for running results dialog box

## Knowledge points
* Look at the project code yourself