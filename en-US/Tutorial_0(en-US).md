There are currently two ways to obtain this project application:
* ~~[Release page](https://github.com/NyagekiFumenProject/OngekiFumenEditor/releases)~~(not recommended)
*Compile by yourself
* [Pre-build for lazy](https://next.nageki-net.com/fumen/editor/get) <- Highly recommended
* GithubAction compilation <- Highly recommended

### Release page
~~This generally places software versions with stable functions, but the code and content may not be the latest~~<br>
It’s not like someone really has the latest Github Action, so they don’t have to use the coldest and oldest one. No way.

### Compile by yourself
Here you can compile the latest code yourself, and it is also convenient for debugging software and modifying functions.
1. Install Visual Studio 2022 (optional, for IDE debugging)
2. Install the .NET SDK (version pinned by `global.json` in the repo root; the app targets `net10.0-windows`)
3. git clone this project (you also need to recursively clone the submodule repo)
4. Open OngekiFumenEditor.sln
5. Compile
6. Run!

### GithubAction compilation
Here you can also use Github's official CI tool to automatically compile the project. If you are that kind of lazy dog, or don't know how to code but want to experience the latest content, you can try this:
1. Register a Github account and log in
2. Fork this project<br/>
![image](https://user-images.githubusercontent.com/7549173/158733119-9e4767f1-b161-472d-9b7e-9730e4f8dbf7.png)
1. Go to the project you forked, click Action, and agree<br/>
![image](https://user-images.githubusercontent.com/7549173/158733192-bcb88f4c-64e4-47c3-b7e6-8ead51a3325f.png)
1. Click `Build Program`, and then click `Run workflow` on the right. After you have selected the options (usually you don’t need to touch them), you can click the green button `Run workflow`, and GithubAction will start to compile the project for you<br/ >
![image](https://user-images.githubusercontent.com/7549173/158733376-6edc3032-ce05-4839-8d92-425359a484ca.png)
1. Refresh the page and you will see the progress of the compilation task<br/>
![image](https://user-images.githubusercontent.com/7549173/158733534-e0c7cbbd-e0f1-4421-8c4b-b700cfb14fd9.png)
1. After the execution is completed, you can click on the task details, click on Summary and pull down to the Artifact download at the bottom<br/>
![image](https://user-images.githubusercontent.com/7549173/158734546-f76a834f-a036-4649-b650-3d02664df40d.png)


### How to update the application (compiled through GithubAction)
1. Go to the homepage of your fork project
![image](https://user-images.githubusercontent.com/7549173/174133879-6f940e8e-a09f-4a0a-adc1-9d5635b169c1.png)
2. Go straight to your Action item and perform similar operations as described above.

### warn
Code compiled through **self-compilation** or **GithubAction** can be guaranteed to be the latest, but it is not guaranteed to be stable and available. It is recommended to use the master branch to check it out first, or debug it yourself.