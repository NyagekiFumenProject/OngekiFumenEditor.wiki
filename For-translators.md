There are currently two methods:
* [Through third-party tools](https://github.com/NyagekiFumenProject/OngekiFumenEditor/wiki/For-translators#through-third-party-tools)
* [Manual editing](https://github.com/NyagekiFumenProject/OngekiFumenEditor/wiki/For-translators#Manual%-editing)

### Through third-party tools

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