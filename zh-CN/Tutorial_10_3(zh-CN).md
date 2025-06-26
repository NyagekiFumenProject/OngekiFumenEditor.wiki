### 如何调试脚本?
---

## 前置
你需要安装以下工具之一:
1. dnspy
2. VisualStudio 2022
3. Rider

## 如何调试(基于使用VisualStudio 2022)
1. 制谱器程序打开.nyagekiScipt脚本
2. 编写代码, 但需要在执行开始前(或者你需要调试的地方)添加C#代码`System.Diagnostics.Debugger.Break();`
3. 写完脚本后，建议先点击**检查脚本**，检查一下语法错误，此时并不会直接执行脚本内容。
4. 确定好无误后，选择编辑器目标(或者不需要编辑器作为目标)
5. 打开visual studio，依次点击菜单`调试`->`附加到进程`,然后找到制谱器程序`OngekiFumenEditor.exe`
6. 确定好以上无误后, 可以点击**运行脚本** ，当脚本代码执行到Break()时，调试器就会挂起来
