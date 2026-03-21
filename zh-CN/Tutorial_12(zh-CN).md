完整默认快捷键文档（`KeyBindingDefinition` 定义）：
https://github.com/NyagekiFumenProject/OngekiFumenEditor/blob/master/OngekiFumenEditor/docs/keybinding-definition-reference.md

## 编辑器
* `Ctrl` + `Z` : 撤销操作
* `Ctrl` + `Y` 或 `Ctrl` + `Shift` + `Z`: 恢复操作
* `Ctrl` + `S` : 保存项目和谱面
* `Ctrl` + `C` : 复制(部分支持)的物件，如果只复制一个则也会钦定成笔刷模式下的生成模板
* `Ctrl` + `V` : 粘贴生成新的复制物件到指针的位置
---
* `Q` : 切换 编辑模式/预览模式
* `C` : 批量给已选择的Tap/Hold等物件设置IsCritical属性
* `Space` : 快速播放/暂停谱面播放
* `Delete` : 删除已选物件
* `ESC` : 取消选择已选物件
---
* `Alt` + `~` : 智能快速选择左墙物件
* `Alt` + `1` : 智能快速选择红线物件
* `Alt` + `2` : 智能快速选择绿线物件
* `Alt` + `3` : 智能快速选择蓝线物件
* `Alt` + `4` : 智能快速选择右墙物件
* `单选Tap/Hold物件` + `~` : 将单选的Tap/Hold物件快速放置到左墙上
* `单选Tap/Hold物件` + `1` : 将单选的Tap/Hold物件快速放置到红线上
* `单选Tap/Hold物件` + `2` : 将单选的Tap/Hold物件快速放置到绿线上
* `单选Tap/Hold物件` + `3` : 将单选的Tap/Hold物件快速放置到蓝线上
* `单选Tap/Hold物件` + `4` : 将单选的Tap/Hold物件快速放置到右墙上
---
* `Alt` + `鼠标滚轮` : 快速调整节拍细分倍率
* `Shift` + `鼠标滚轮` : 快速调整水平轴单位显示间距
* `Alt` + `B` : 开启/关闭 [笔刷模式](https://github.com/NyagekiFumenProject/OngekiFumenEditor/wiki/14.-%E5%BF%AB%E6%8D%B7%E9%94%AE&%E4%BE%BF%E6%8D%B7%E6%93%8D%E4%BD%9C#%E7%AC%94%E5%88%B7%E6%A8%A1%E5%BC%8F)
* `Alt` + `S` : 一直显示曲线控制物件
---
* `鼠标中键` + "按住拖动" ： 拖动编辑器画布
* `鼠标中键` + "按下松开" ： 复位水平位置
* `单/多选Start/Next物件` + `A` : 快速添加新的Next物件到鼠标对应的位置
* `单选Hold物件` + `A` : 快速添加新的HoldEnd物件到鼠标对应的位置
* `单选Next或LaneCurvePathControl物件` + `C` : 快速添加新的LaneCurvePathControl物件到鼠标对应的位置
* `单/多选Flick物件` + `F` : 快速改变Flick物件的方向
* `单选可击打轨道Start/Next物件` + `S` : 快速改变可击打轨道类型
## 注释:

### 笔刷模式
可以事先复制一个符合条件的物件，然后开启笔刷模式。笔刷模式开启后，用户可以直接点击编辑器界面立马生成被复制的物件，在此模式下，轨道物件无法被点击。
