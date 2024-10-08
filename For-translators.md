There are currently two methods:
* [Visual Studio 2022](https://github.com/NyagekiFumenProject/OngekiFumenEditor/wiki/For-translators#visual-studio-2022-latest-version-need)
* [Through third-party tools](https://github.com/NyagekiFumenProject/OngekiFumenEditor/wiki/For-translators#through-third-party-tools)
* [Manual editing](https://github.com/NyagekiFumenProject/OngekiFumenEditor/wiki/For-translators#Manual-editing)

### Visual Studio 2022 (latest version updated need)
1. Update your Visual Studio 2022 to latest version.
2. Open .sln file
![image](https://github.com/user-attachments/assets/3e4e4099-54e7-4ce5-ad9e-629369ff92a3)
3. Double click OngekiFumenEditor/Properties/Resources.resx
4. Seek and translate grids which highlighted
5. If you want to translate to new language, just create new resource file(.resx) in folder Properties and named like `Resources.<Lang_Code>.resx`
![image](https://github.com/user-attachments/assets/2edc58c1-b5b5-4067-a306-2ddcf0d0294d)

### Through third-party tools
We use third-party tool [Zeta Resource Editor](https://www.zeta-resource-editor.com/index.html) to manage the. resx files required for the project. For the convenience of management, we have provided corresponding project files in repo. Therefore, you manage and create through the following methods:
1. Download [Zeta Resource Editor](https://www.zeta-resource-editor.com/index.html) and open it.
2. Clone entire [OngekiFumenEditor](https://github.com/NyagekiFumenProject/OngekiFumenEditor) repo (and its dependencies).
![image](https://github.com/NyagekiFumenProject/OngekiFumenEditor/assets/7549173/2d0236fe-7f3d-4893-88f1-543109b3d442)

3. Click `Open project file` and select `OngekiFumenEditor.zreproj`
4. If you want to find out which texts in a certain language have not been translated, you can click on the column header corresponding to the language 
![image](https://github.com/NyagekiFumenProject/OngekiFumenEditor/assets/7549173/1c794390-76a0-4476-9be4-9cebef31ab33)
5. If you want to create a new language, you can follow the steps in the above figure. After the generation is completed, you can translate it according to the above steps

### Manual editing
* download these .resx file (or clone entire repo), and then translate them.
  * [OngekiFumenEditor/Resources.resx](https://raw.githubusercontent.com/NyagekiFumenProject/OngekiFumenEditor/master/OngekiFumenEditor/Properties/Resources.resx)
  * [Gemini/Resources.resx](https://github.com/NyagekiFumenProject/gemini/raw/master/src/Gemini/Properties/Resources.resx)
  * [Gemini.Modules.Output/Resources.resx](https://raw.githubusercontent.com/NyagekiFumenProject/gemini/master/src/Gemini.Modules.Output/Properties/Resources.resx)

Just translate the content of the `<value>` sub nodes under the `<data>` node, for example:
```xml
<data name="DesignMode" xml:space="preserve">
    <value>Design Mode</value>
</data>
```
translated(Chinese):
```xml
<data name="DesignMode" xml:space="preserve">
    <value>设计模式</value>
</data>
```
If you have completed the translation or modification, save the files. If you are translating into another language, you also need to change the .resx file extension, which is named in the format `Resources.<Lang_Code>.resx`. If you translate it into Japanese, you only need to change the file name to `Resources.ja.resx`, Lang_Code can be found through this [website](https://www.w3schools.com/tags/ref_language_codes.asp)

All the above steps have been completed, and files can be copied to its original file path. Or send these files to me via email