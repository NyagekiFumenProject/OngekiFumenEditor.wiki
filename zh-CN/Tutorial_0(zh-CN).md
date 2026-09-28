目前有两种方式来获取本项目应用:
* ~~[Release页面](https://github.com/NyagekiFumenProject/OngekiFumenEditor/releases)~~(不推荐)
* 自行编译
* [超级懒狗预编译下载](https://next.nageki-net.com/fumen/editor/get) <- 强烈推荐
* GithubAction编译 <- 强烈推荐

### Release页面
~~这里一般放置功能稳定的软件版本，但代码及内容可能不是最新最热的~~<br>
不会真有人放着最新最热的GithubAction不用跑去用最冷最旧吧，不会吧不会吧

### 自行编译
这里可以自己编译出最新最热的代码，也能方便调试软件以及修改功能
1. 安装VisualStudio2022（可选，用于IDE调试）
2. 安装 .NET SDK（版本要求见仓库根目录 `global.json`；应用目标框架为 `net10.0-windows`）
3. git clone此项目(也需要递归克隆子模块repo)
4. 打开OngekiFumenEditor.sln
5. 编译
6. 运行！

### GithubAction编译
这里也能通过Github官方自带的CI工具去自动编译项目，如果你是那种懒狗，或者不会代码但想体验最新最热的内容的话，可以试试这个：
1. 注册一个Github账号，并登录
2. fork一下本项目<br/>
![image](https://user-images.githubusercontent.com/7549173/158733119-9e4767f1-b161-472d-9b7e-9730e4f8dbf7.png)
3. 去到自己fork好的项目地方，点击Action，同意<br/>
![image](https://user-images.githubusercontent.com/7549173/158733192-bcb88f4c-64e4-47c3-b7e6-8ead51a3325f.png)
4. 点击`Build Program` , 再点击右侧的`Run workflow`,钦定好选项的话(一般不用动)就可以点击绿色按钮`Run workflow`，GithubAction就会开始帮你编译本项目惹<br/>
![image](https://user-images.githubusercontent.com/7549173/158733376-6edc3032-ce05-4839-8d92-425359a484ca.png)
5. 刷新一下页面就会看到编译任务进度了<br/>
![image](https://user-images.githubusercontent.com/7549173/158733534-e0c7cbbd-e0f1-4421-8c4b-b700cfb14fd9.png)
6. 等执行完成了就可以点开任务详情，点开Summary拉到最下面的Artifact下载即可<br/>
![image](https://user-images.githubusercontent.com/7549173/158734546-f76a834f-a036-4649-b650-3d02664df40d.png)


### 如何更新应用(通过GithubAction编译)
1.去到自己fork的项目主页
![image](https://user-images.githubusercontent.com/7549173/174133879-6f940e8e-a09f-4a0a-adc1-9d5635b169c1.png)
2.直奔自己的Action项，按照上文内容进行相似操作。

### 警告
通过**自行编译**或者**GithubAction编译**的代码能保证最新最热，但不保证是稳定可用的，建议先使用master分支看看，或者自己debug。


